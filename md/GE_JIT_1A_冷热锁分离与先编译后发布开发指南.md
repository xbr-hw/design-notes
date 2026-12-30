# GE JIT 1A：冷热锁分离与先编译后发布开发指南

> 目标读者：直接在本仓库编码、补 UT 并提交合入的开发 agent / 工程师。  
> 代码基线：`upstream/develop (4a73a5f5a) + PR #7263 (7404a88e0)`。  
> 关联缺陷剖析条目：`L-01`（主目标）、`C-03`（顺带收敛）。

## 1. 目标与明确不做范围

### 1.1 目标
1. **消除冷热锁阻塞（`L-01`）**：同一 `UserGraphControl` 下有多个 `JitExecutor` 并发时，一个执行器触发慢冷编译、`Fork + Load` 或首次 `Load`，不再阻塞其他执行器的 Guard 命中热路径（`TryExecuteWithoutProcess`、`TryExecuteWithoutProcessWithCallback`、`ProcessAndExecuteGraphAsync` 热命中分支）。
2. **先编译后发布（收敛 `C-03`）**：新 GEP 在 `GuardCheckCache` 之外完成图拷贝、打标、编译、`SetCompiled`、`Match` 自检、`ApplyFixedFeatureMemory` 与 `Load`，全部成功后才发布进 `cache_models_` 与 `geps_to_inner_ge_graph_id_`；任何中间步骤失败均执行回滚，不在缓存和 `GraphManager` 中残留脏状态。

### 1.2 明确不做（不要擅自扩scope）
- 不做多路冷编译并发 Single-Flight / 编译中状态机（不做原讨论中的 1B / `L-04`）。冷编译、`Fork + Load`、首次 `Load` 仍由 `compile_mutex_` 串行化。
- 不做 `ModelConverter` 读写分离（`P-01`）——因为 `compile_mutex_` 继续串行化冷编译和 `Fork + Load`，天然维持单写安全。
- 不做运行期单 GEP 真实卸图（`C-01`）。

---

## 2. 现状问题与关键前提

当前 `UserGraphControl`（`api/session/jit_execution/user_graph_ctrl.h:129`）只有一把 `compile_mutex_`，被所有 `JitExecutor` 共享为 `mutex_`：

- `ProcessAndExecuteGraphAsync`（`jit_executor.cc:480-505`）持 `mutex_` 调用 `GetOrCompileGuardedExecutionPoint` → `CompileAndLoad`，锁内包含 `CopySlicedGraph`、FE/TBE/AutoFuse 编译、`g++` Guard SO 编译、`Fork` 与 `Load`。
- 热路径 `TryExecuteWithoutProcessWithCallback`（`jit_executor.cc:512-565`）、`TryExecuteWithoutProcess`（`jit_executor.cc:567-605`）和 `LoadGraph`（`jit_executor.cc:246-272`）也必须先抢同一把 `mutex_`。
- `FindOrCreateGuarded`（`guard_cache.cc:88-105`）在编译开始前就把未编译的 `GuardedExecutionPoint` 插入 `cache_models_`，且 `Compile` / `CompileAndLoad` 在调用 `compile_context_.Compile` 前就把 `gep->GetUid() -> instance_id` 写入 `geps_to_inner_ge_graph_id_`（`jit_executor.cc:608,644`），失败时不回滚。
- **隐藏写冲突**：`JitExecutor::CompileGraph`（`jit_executor.cc:217-229`）在锁内修改共享 `ep->GetSlicedGraph()` 的 Data 节点属性 `ATTR_NAME_HOST_TENSOR_AS_MODEL_INPUT`，如果不先消除这处共享图写，就无法安全地在 `cache_mutex_` 外执行 `CopySlicedGraph()`。
- **CMC 磁盘恢复兼容性**：`ExecutionPointUtil::RestoreExecutionPoint`（`utils/execution_point_util.cc:138-144`）和 `GuardedExecutionPointUtil::RestoreGuardedExecutionPoint`（`utils/guarded_execution_point_util.cc:161-180`）会把从磁盘恢复的 GEP 以 `compiled_ = false` 且已加载 `matcher_`（Guard SO）的状态放入 `cache_models_`。拆分后慢路径必须保留对这类 GEP 原地编译并发布的兼容逻辑。

---

## 3. 核心设计：双锁模型与严格锁序

### 3.1 两把锁的职责边界

在 `UserGraphControl` 中将单一 `compile_mutex_` 拆为：

| 锁 | 定位 | 保护对象 | 严禁在持锁期间执行的操作 |
|---|---|---|---|
| `cache_mutex_` | **短临界区锁** | `GuardCheckCache` 读写/发布/淘汰、`user_graph_id_to_ins_id`、`fixed_feature_memory_settings_`、`JitExecutor::geps_to_inner_ge_graph_id_` 并发访问、`JitExecutor::compiled_ge_graph_id_` 读快照 | `CopySlicedGraph`、`Compile`、`Fork`、`Load`、`g++`、`Execute`、`aclrtSynchronizeStream` |
| `compile_mutex_` | **慢路径串行锁** | Guard miss 冷编译、首次 `Fork + Load`、预编译后的首次 `Load`（`auto_load && !GetLoadFlag`）、CMC 恢复 GEP 的首次编译、`CompileCompleteGraph` | 热路径 Guard 命中绝不获取 `compile_mutex_` |

> 说明：虽然 `geps_to_inner_ge_graph_id_` 和 `compiled_ge_graph_id_` 是 `JitExecutor` 私有成员，但 `Finalize()` / `IsUserGraphNeedRebuild()` 可能由外部线程调用，因此读/写快照统一走 `cache_mutex_`。

### 3.2 严格锁序（防死锁铁律）

```text
compile_mutex_  -->  cache_mutex_  -->  (ExecutionOrder::mutex_ / GuardedExecutionPointUtil::gep_util_mutex_)
```

- 允许在已持有 `compile_mutex_` 时**短暂嵌套获取** `cache_mutex_`。
- **严禁**在持有 `cache_mutex_` 时获取 `compile_mutex_`。
- `ExecutionOrder::mutex_` 与 `GuardedExecutionPointUtil::gep_util_mutex_` 为叶子锁，持它们期间不得反向获取 `cache_mutex_` 或 `compile_mutex_`。

### 3.3 双检发布流程（`GetOrCompileGuardedExecutionPoint`）

```text
1. [热路径] 仅加 cache_mutex_
   - 检查 guarded_execution_cache_[ep] + ep->FindGuardedByCompiledGraphId(id, compile_inputs)
     若 JIT_GEP_COMPILED(gep) 且 (!auto_load || graph_manager_.GetLoadFlag(instance_id))
     -> 填 GuardedExecutionInfo{instance_id, gep->GetGraph()}，解锁返回 SUCCESS（不碰 compile_mutex_）
   - 退而调用 ep->FindGuarded(compile_inputs)
     若 JIT_GEP_COMPILED(gep) 且 geps_to_inner_ge_graph_id_ 命中且 (!auto_load || GetLoadFlag(instance_id))
     -> 更新 guarded_execution_cache_[ep]，填 GuardedExecutionInfo，解锁返回 SUCCESS（不碰 compile_mutex_）
   - 否则释放 cache_mutex_，进入慢路径

2. [慢路径] 加 compile_mutex_（之后只允许短暂加/放 cache_mutex_）
   - 二次检查（DCL）：短暂加 cache_mutex_ 调用 ep->FindGuarded(compile_inputs)，立即释放 cache_mutex_
     - 分支 A：JIT_GEP_COMPILED(gep)
       - 若本 executor 未登记 gep->GetUid()：
         Fork -> SetDeviceCached -> ApplyFixedFeatureMemory -> Load
         失败则 graph_manager_.RemoveGraph(forked_id)，不写入任何 map
         成功后短锁 cache_mutex_：写 geps_to_inner_ge_graph_id_、gep->SetForked(forked_id)、guarded_execution_cache_[ep]
       - 若已登记但 auto_load && !GetLoadFlag(instance_id)：
         ApplyFixedFeatureMemory -> Load
         成功后短锁 cache_mutex_：更新 guarded_execution_cache_[ep]
     - 分支 B：gep != nullptr && !gep->Compiled()（CMC 磁盘恢复的未编译 GEP）
       - 在 compile_mutex_ 下（不持 cache_mutex_）执行：
         GenNewGraphId -> Compile -> SetDeviceCached -> Match(inputs) -> ApplyFixedFeatureMemory -> Load
         失败则 RemoveGraph(instance_id)，保持 gep->compiled_ == false，不写映射
         成功后短锁 cache_mutex_：SetCompiled + 写 geps_to_inner_ge_graph_id_、compiled_ge_graph_id_、guarded_execution_cache_[ep]
         （注意：见第 5 节关于 CMC 恢复 GEP 的 matcher_ 与 SetCompiled 细节）
     - 分支 C：gep == nullptr（真正 Guard miss）
       - 在 compile_mutex_ 下（不持 cache_mutex_）执行先构建后发布：
         candidate = ep->CreateCandidateGuarded()（内部 CopySlicedGraph，不进入 cache_models_）
         MarkHostTensorInputs(candidate->GetGraph(), compile_inputs)
         instance_id = GenNewGraphId()
         cmc_.CreateKeyOptionForGuardedExecutionPoint(candidate.get(), options)
         Compile(instance_id, candidate->GetGraph(), ...)
         SetDeviceCached(device_id_)
         candidate->SetCompiled(instance_id, ResolveCompiledGraph(...))
         candidate->Match(compile_inputs)
         ApplyFixedFeatureMemory(instance_id)
         Load(instance_id, load_options, stream)
       - 任意步骤失败：
         若已调用 AddGraph/Compile 则 graph_manager_.RemoveGraph(instance_id)
         撤销本次未发布 candidate 在 CMC 的登记（不留下孤儿 key / updated_eps_）
         局部 unique_ptr candidate 析构自动关闭 memfd/dlclose，cache_models_ 与映射零污染
       - 全部成功后短锁 cache_mutex_：
         published = ep->PublishCompiledGuarded(std::move(candidate))
         写 geps_to_inner_ge_graph_id_[published->GetUid()] = instance_id
         写 compiled_ge_graph_id_.emplace_back(instance_id)
         写 guarded_execution_cache_[ep] = {true, published->GetCompiledGraphId(), instance_id}
```

> **重要**：慢路径分支 A/B 从 `cache_mutex_` 拿到 `GuardedExecutionPoint *` 后若释放 `cache_mutex_`，在 `compile_mutex_` 下是否有其他线程会触发容量淘汰从而释放该 `gep`？不会——因为**只有** `compile_mutex_` 持锁线程会调用 `PublishCompiledGuarded` 执行容量淘汰。在代码注释中明确写出该不变量，并在分支 B 完成时重新持 `cache_mutex_` 操作 `cache_models_` 所属对象。

---

## 4. 逐文件修改清单

### 4.1 `api/session/jit_execution/exe_points/execution_order.cc`
- 修改 `ExecutionOrder::GetInputTensors(bool &is_unknown_input_shape)`（L245-251）：
  - 在函数开头加 `std::lock_guard<std::mutex> locker(mutex_);`，保护 `graph_inputs_` 的惰性构造与 `is_unknown_input_shape_` 读写，不再依赖外部 `compile_mutex_`。
  - 注意检查调用方是否已持有 `ExecutionOrder::mutex_`（当前 `user_graph_ctrl.cc:357,433,498` 均未持有，无重入风险）。

### 4.2 `api/session/jit_execution/exe_points/guarded_execution_point.{h,cc}`
- 将 `bool compiled_{false};` 改为 `std::atomic<bool> compiled_{false};`：
  - `Compiled()` 使用 `compiled_.load(std::memory_order_acquire)`。
  - `SetCompiled(...)` 先完成 `matcher_.LoadGuardCheckFunc(graph)`、`compiled_graph_`、`compiled_graph_id_` 赋值，最后 `compiled_.store(true, std::memory_order_release)`。
- `GuardCheckFuncCaller::UnloadGraphCheckFunc()` 改为**非 `const` 且幂等**：
  - `mmDlclose(so_handle_)` 后置 `so_handle_ = nullptr; func_ = nullptr;`。
  - `close(file_handle_)` 后置 `file_handle_ = -1;`。
  - 增加 `~GuardCheckFuncCaller() { (void)UnloadGraphCheckFunc(); }`，保证局部 `candidate` GEP 编译/加载失败析构时自动回收 `memfd` 与 `dlopen` 句柄，不会泄漏 fd。
  - 确认 `RemoveItem()` 调用处与 `~GuardCheckFuncCaller()` 共存时因为幂等置空不会二次 `dlclose`/`close`。
- `SetForked(uint32_t)` 仅在持 `cache_mutex_` 时调用（可在头注释中注明）。

### 4.3 `api/session/jit_execution/exe_points/guard_cache.{h,cc}` 与 `execution_point.h`
- 在 `GuardCheckCache` 新增：
  - `std::unique_ptr<GuardedExecutionPoint> CreateCandidateGuarded()`：
    - 构造 `auto gep = MakeUnique<GuardedExecutionPoint>(owner_point_);`
    - 调用 `gep->CopySlicedGraph()`，成功返回 `gep`，失败返回 `nullptr`。
    - **不修改 `cache_models_`**，不触发淘汰与排序。
  - `GuardedExecutionPoint *PublishCompiledGuarded(std::unique_ptr<GuardedExecutionPoint> gep)`：
    - 校验 `gep != nullptr`；调用方必须持有 `cache_mutex_`。
    - 执行与现有 `AddCompiledCompiledGraph` 一致的容量检查与淘汰（`max_cache_count_ <= cache_models_.size()` 时找 `priority_` 最小项，`swap` 到末尾、`RemoveItem()`、`pop_back()`）。
    - **细节**：若候选 GEP 已通过 `SetCompiled` 编译成功，淘汰逻辑需注意仅在真正插入前检查容量；不要对 `gep` 再调 `CopySlicedGraph()`。
    - `cache_models_.emplace_back(std::move(gep))`，按 `priority_` 降序排序，返回已发布对象裸指针。
- 在 `ExecutionPoint`（`execution_point.h`）增加薄转发：
  - `CreateCandidateGuarded()`
  - `PublishCompiledGuarded(std::unique_ptr<GuardedExecutionPoint> gep)`
- 保留 `FindGuarded` / `FindGuardedByCompiledGraphId` 只做遍历 + `IncrementPriority()`（原子）。如既有 UT 直接调用 `FindOrCreateGuarded`，保留该接口不破坏存量 UT，但生产主路径不再调用。

### 4.4 `api/session/jit_execution/utils/guarded_execution_point_util.{h,cc}` 与 `execution_point_util.{h,cc}`
- 新增回滚接口 `RemoveGuardedExecutionPointGraphKey(const GuardedExecutionPoint *gep)`（注意保留这两个文件既有的 CRLF 行尾，不要整文件转 LF）：
  - 在 `GuardedExecutionPointUtil` 持 `gep_util_mutex_` 从 `gep_to_gep_graph_key_` 擦除 `gep->GetUid()`。
  - 在 `ExecutionPointUtil` / `CompiledModelCache`（`cache/compiled_model_cache.{h,cc}`）暴露轻量转发 `RemoveKeyForGuardedExecutionPoint(const GuardedExecutionPoint *gep)`；或者仅在 `PublishCompiledGuarded` 成功后才向 `updated_eps_` 插入 `ep`（当前 `CreateKeyOptionForGuardedExecutionPoint` 在 L64 提前做了 `updated_eps_.insert(ep)`，失败回滚时要避免留下无 GEP 的 `ep` 导致 `SaveExecutionPoint` 报错）。
  - **推荐做法**：在 `CreateKeyOptionForGuardedExecutionPoint` 中增加可选开关或拆分 `MarkEpUpdated(const ExecutionPoint *ep)`，仅在发布成功后调用 `updated_eps_.insert(ep)`，并在失败时调用 `RemoveGuardedExecutionPointGraphKey(candidate.get())`。

### 4.5 `api/session/jit_execution/user_graph_ctrl.{h,cc}`
- `user_graph_ctrl.h`：
  - 新增 `std::mutex cache_mutex_;`，保留 `std::mutex compile_mutex_;`。
- `user_graph_ctrl.cc`：
  - `AddGraphInstance()`（L285-294）：向 `JitExecutor::Create` 同时透传 `cache_mutex_` 与 `compile_mutex_`。
  - `CompileCompleteGraph()`（L325-343）：继续持 `compile_mutex_`，在读写 `user_graph_id_to_ins_id`（L328, L338）时嵌套短锁 `cache_mutex_`。
  - `GetCompiledGraphSummary()`（L398-414）：读 `user_graph_id_to_ins_id`（L400）改为在 `cache_mutex_` 下查表并拷贝 `instance_id` 后再调 `graph_manager_.GetCompiledGraphSummary`。
  - `GetCompiledGraphId()`（L422-451）：`user_graph_id_to_ins_id` 查询与 `ep->FindGuarded(inputs)` 全部放在 `cache_mutex_` 下（`order_.GetInputTensors` 自身已有叶子锁，可放在锁内或锁外）。
  - `SetGraphFixedFeatureMemoryBase()`（L471-482）：写 `fixed_feature_memory_settings_[type]` 改为加 `cache_mutex_`。

### 4.6 `api/session/jit_execution/jit_executor.{h,cc}`
- `JitExecutor::Create` 与构造函数同时接收 `std::mutex &cache_mutex` 和 `std::mutex &compile_mutex`（成员替换原 `mutex_`）。
- `GuardedExecutionInfo`（`jit_executor.h:101-104`）：
  ```cpp
  struct GuardedExecutionInfo {
    uint32_t instance_id{0U};
    ComputeGraphPtr compiled_graph{nullptr};
  };
  ```
  不再把裸指针 `GuardedExecutionPoint *` 带出 `cache_mutex_`；同步把 `MallocOutputsForStatic` 第二参数从 `const GuardedExecutionPoint *gep` 改为 `const ComputeGraphPtr &compiled_graph`。
- **`JitExecutor::CompileGraph`（L206-243）关键修复**：
  - 删除 L220-231 中直接修改共享 `ep->GetSlicedGraph()` Data 节点属性 `ATTR_NAME_HOST_TENSOR_AS_MODEL_INPUT` 的代码。
  - 改为：热检查 `cache_mutex_` 命中已编译 GEP 直接返回；未命中则获取 `compile_mutex_`，创建 `candidate = ep->CreateCandidateGuarded()`（私有副本），在 `candidate->GetGraph()` 上执行 host 输入打标（直接复用 `JitInputUtils::MarkHostTensorInputs` 或保留与原逻辑等价的 `need_host_idxs` 打标 helper），再完成 `Compile` → `SetCompiled` → `cache_mutex_` 内发布。
  - **验证点**：原 `CompileGraph` 接收 descriptor-only `inputs`，其 placement 可能不是 host，因此**不能**直接把 `JitInputUtils::MarkHostTensorInputs(graph, inputs)` 当等价替代，应保留基于 `ep->GetSlicedNeedHostIdxs()` 对私有拷贝图 `candidate->GetGraph()` 打标。
- **`TryExecuteWithoutProcess`（L567-605）与 `TryExecuteWithoutProcessWithCallback`（L512-565）**：
  - 锁从原 `mutex_` 替换为 `cache_mutex_`；**绝不获取 `compile_mutex_`**。
- **`LoadGraph`（L246-272）**：
  - 查 `FindGuarded` + `geps_to_inner_ge_graph_id_` 用 `cache_mutex_`，释放后调用 `compile_context_.Load` 前需串行化则获取 `compile_mutex_`（保持与慢路径 `auto_load` 一致，防止同 `instance_id` 并发 `Load`）。
- **`GetOrCompileGuardedExecutionPoint`（L440-478）与 `CompileAndLoad`（L628-682）**：
  - 按第 3.3 节双检发布流程重写，把慢路径 `Fork + Load`、`CMC` 恢复原地编译、`candidate` 编译+自检+Load 三条分支抽成清晰的小 helper 函数（控制单函数 ≤ 50 NBNC 行）。
- **`ProcessAndExecuteGraphAsync`（L480-505）**：
  - 调用 `GetOrCompileGuardedExecutionPoint` 时**不**在外层持有锁（避免与函数内部先 `cache_mutex_` 再释放后取 `compile_mutex_` 的锁序冲突）。
  - `if (need_malloc_output)` 调 `MallocOutputsForStatic(execution_info.instance_id, execution_info.compiled_graph, outputs)`：不再依赖 `gep` 裸指针，静态图 `compiled_graph` 通过 `std::shared_ptr` 保活。
- **`ApplyFixedFeatureMemory`（L679-692）**：
  - 加短锁 `cache_mutex_` 拷贝一份 `fixed_feature_memory_settings_` 局部副本后解锁，再调用 `graph_manager_.SetFixedFeatureMemoryBase`。
- **`IsUserGraphNeedRebuild`（L694-700）**：
  - 加短锁 `cache_mutex_` 拷贝 `compiled_ge_graph_id_` 局部副本后解锁，再遍历调用 `compile_context_.IsGraphNeedRebuild`。
- **`Finalize`（L175-199）**：
  - 清空 `guarded_execution_cache_`、`geps_to_inner_ge_graph_id_`、`compiled_ge_graph_id_` 时加 `cache_mutex_`。

---

## 5. 关键坑点与红线

1. **禁止共享 `ep->GetSlicedGraph()` 再被写入**：改前必须全量 grep `GetSlicedGraph()`，确保 `CompileGraph` 移走打标逻辑后，稳态下 `sliced_graph_` 严格只读，否则锁外 `CopySlicedGraph()` 会与属性写并发破坏 protobuf。
2. **CMC 恢复的 GEP 分支（`gep != nullptr && !gep->Compiled()`）不能漏**：
   - `GuardedExecutionPointUtil::RestoreGuardedExecutionPoint` 已经加载过 `matcher_` 并设好 `compiled_graph_`、`compiled_ = false`。
   - 若直接走 `SetCompiled`，`matcher_.LoadGuardCheckFunc` 会重复 `memfd_create + dlopen` 一次并覆盖之前的句柄。由于我们已把 `UnloadGraphCheckFunc()` 改为幂等且析构自动调用，可在 `LoadGuardCheckFunc` 开头（或新增分支）先调 `UnloadGraphCheckFunc()` 避免泄漏旧句柄。
3. **淘汰竞态与悬空指针**：
   - 任何从 `cache_mutex_` 出来的接口都禁止返回 `GuardedExecutionPoint *`。
   - `GetOrCompileGuardedExecutionPoint` 慢路径分支 A/B 释放 `cache_mutex_` 后仍持有 `compile_mutex_`，而只有 `compile_mutex_` 会触发 `PublishCompiledGuarded` 淘汰，所以慢路径内部是安全的；但退出慢路径返回给 `ProcessAndExecuteGraphAsync` 之前，必须转为 `{instance_id, compiled_graph}`。
4. **失败回滚必须覆盖所有中间态**：
   - `Compile` 成功但 `SetCompiled` / `Match` / `ApplyFixedFeatureMemory` / `Load` 失败：调用 `graph_manager_.RemoveGraph(instance_id)`，且若为新 `candidate` 则撤销 CMC 登记。
   - `Fork` 成功但 `SetDeviceCached` / `ApplyFixedFeatureMemory` / `Load` 失败：调用 `graph_manager_.RemoveGraph(forked_id)`，不写 `geps_to_inner_ge_graph_id_`，不调 `gep->SetForked(forked_id)`。
   - 确认 `RemoveGraph` 对只 `AddGraph` 过未 `Load` 的图可以安全清理（失败回滚时打印 `GELOGW` 而不是再次 `GE_ASSERT_SUCCESS` 吞掉原始错误码）。
5. **代码规范红线**：
   - 遵循 `docs/zh/contributions/coding_red_lines.md`：不在头文件定义 inline static / 全局状态。
   - 保持 `guarded_execution_point_util.{h,cc}`、`execution_point_util.{h,cc}` 原有 CRLF 行尾。

---

## 6. 测试与验收标准

### 6.1 必补 UT（全部需按 RED → GREEN 实测：未改生产代码前失败，改后通过）
测试文件位置：`tests/ge/ut/ge/jit_execution/`（`jit_executor_unittest.cc`、`user_graph_ctrl_unittest.cc`、`guard_cache_unittest.cc`）。

1. **慢编译不阻塞 Guard 命中（`L-01` 核心验证）**：
   - 准备 2 个 `JitExecutor`；先让 Executor 1 编译并加载 shape A。
   - Executor 1 触发 shape B 冷编译，在 mock `Compile` 中用条件变量阻塞住（不释放）。
   - 同时让 Executor 2 调用 `TryExecuteWithoutProcess` / `TryExecuteWithoutProcessWithCallback` / `Execute`（`ProcessAndExecuteGraphAsync` 热命中分支）跑 shape A。
   - 断言：Executor 2 在 Executor 1 被释放前（如 2 秒超时内）成功返回 `SUCCESS`；随后释放 Executor 1，shape B 也正常完成。
   - 未改代码前：Executor 2 必定阻塞超时/死锁。
2. **双重检查去重**：
   - 2 个 `JitExecutor` 并发 miss 同一未缓存 shape B。
   - 断言：`Compile` 仅调用 **1 次**，第二个抢到 `compile_mutex_` 的执行器走 `Fork + Load`。
3. **失败回滚零污染（`C-03`）**：
   - 分别注入：`Compile` 失败、`Match` 自检失败、`Load` 失败、`Fork + Load` 失败。
   - 断言：
     - `ep->GetSavedCacheNum()` 不增加；
     - 下一次同 shape 正常请求可重新编译/加载并成功（不会撞 `geps_to_inner_ge_graph_id_.emplace` 失败或复用未加载脏条目）；
     - 失败的内部 `graph_id` 已触发 `RemoveGraph`。
4. **CMC 恢复 GEP 兼容**：
   - 构造 `compiled_ = false` 且已加载 `matcher_` 的恢复态 GEP 放入 `cache_models_`，首次命中验证原地编译成功；若编译失败，保持 `compiled_ == false` 且不留脏映射。
5. **`CompileGraph` 不修改共享 `sliced_graph_`**：
   - 调用 `CompileGraph` 后，断言 `ep->GetSlicedGraph()` 上 Data 节点的 `ATTR_NAME_HOST_TENSOR_AS_MODEL_INPUT` 未被写入，而被写入私有 `gep->GetGraph()`。

### 6.2 构建与验证命令
```bash
# 在 /home/xiebangrui/code/ge 下，加载 toolkit 环境并取消干扰环境变量
cmake --build cmake-build-gcov --target ut_jit_execution -j 16
(
  unset LD_LIBRARY_PATH
  unset ASCEND_OPP_PATH
  ./cmake-build-gcov/tests/ge/ut/ge/ut_jit_execution
)
# 提交前仅检查改动文件
pre-commit run --files <changed_files...>
```
> 注：若 `ut_jit_execution` 实际二进制输出路径略有差异，以 `find cmake-build-gcov -name ut_jit_execution -type f` 为准。
