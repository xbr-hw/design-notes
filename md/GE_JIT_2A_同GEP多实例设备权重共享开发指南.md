# GE JIT 2A：同 GEP 多实例设备权重共享开发指南

> 目标读者：直接在本仓库编码、补 UT 并提交合入的开发 agent / 工程师。  
> 代码基线：`upstream/develop + PR #7263 + PR #7289`。
> 实现状态：PR #7289 已合并；`M-01`、`M-02` 对应的同 GEP 多实例共享路径已完成，跨 GEP 与 Host 侧去重仍不在本指南范围内。
> 关联缺陷剖析条目：`M-01`、`M-02`。

## 1. 目标与明确不做范围

### 1.1 目标
1. **消除同 GEP 多实例设备权重重复占用（`M-01`）**：同一 GEP 被 `N_exec` 个 `JitExecutor` Fork + Load 时，只读下沉 `Const` 权重的设备 HBM 从 `N_exec × W` 降为 `1 × W`。
2. **消除重复 H2D 拷贝与跨流竞态（`M-02`）**：
   - 仅首次加载执行 H2D 拷贝，后续 Fork 实例复用已初始化的设备权重并**跳过** `aclrtMemcpyAsync` / `aclrtMemcpy`。
   - 首次加载完成 H2D 后，通过显式流同步屏障确保写入对其他执行流可见，然后才对外置标志置位 `copy_done = true`。
   - 共享设备权重由独立引用计数控制块 `SharedDeviceWeight` 持有，生命周期严格解耦于单个 `JitExecutor` 的私有 `CachingMemAllocator` / `ScalableAllocator`，保证先卸载 origin 实例时 Fork 实例不会 UAF。
3. **覆盖两类模型形态**：
   - RT2 动态图（含 `SinkWeightData` 与动态图内嵌静态子图 `DavinciModelCreate` / `DavinciModelCreateV2`）。
   - 纯静态图（`ModelManager::LoadModelOnline` → `DavinciModel::InitWeightMem`）。

### 1.2 明确不做（不要擅自扩scope）
- 不做跨 GEP 设备权重共享（不同 GEP 权重排布和 `ATTR_NAME_GRAPH_FLATTEN_OFFSET` 可能不同）。
- 不做 Host 侧 `GeModel::weights_buffer_` 清理与去重（不做原讨论中的 2B / `M-05`）。
- 不触碰 `Variable` / `ConstantOp` / `FileConstant`（它们已由 `VarManager` / `ExternalWeightManager` 提供去重加载语义）。
- **严禁破坏 ABI**：
  - 不修改 `gert::OuterWeightMem` 与 `gert::ModelLoadArg` 结构体布局（`inc/framework/runtime/model_v2_executor.h`）。
  - 不破坏 OM2 C ABI 与 `base/common/om2/dynamic_codegen/info_collect/special_kernel_rules.cc` 的既有端口索引。
  - 默认 `global_data.IsForOm2() == true` 时不向 `SinkWeightData` / `DavinciModelCreate` / `DavinciModelCreateV2` 追加新输入端口。

---

## 2. 现状关键事实（已核对源码）

| 路径 | 关键位置 | 现状 |
|---|---|---|
| Fork 浅拷贝编译结果 | `base/common/model/ge_root_model.cc:809-831` | `GeRootModel::Fork()` 共享 `root_graph_`、`flatten_graph_`、`subgraph_instance_name_to_model_`、`total_weight_size_` 等，但无设备权重共享句柄 |
| RT2 加载入口 | `runtime/v1/hybrid/executor/hybrid_model_rt_v2_executor.cc:1622-1636` | `InitModelArgsAndLoad()` 只传 `&run_ctx_.session_`，`load_args.outer_weight_mem` 为 `{nullptr, 0U}` |
| RT2 权重分配 | `runtime/v2/kernel/memory/sink_weight_assigner.cc:78-100` | `GetOrCreateWeightMem` 在 `outer_weight_mem` 为空时走 `gert_allocator->Malloc(required_size)`（绑定单实例 allocator） |
| RT2 权重拷贝 | `runtime/v2/kernel/common_kernel_impl/memory_copy.cc:666-695` | `SinkWeightData` **无条件**执行 `aclrtMemcpyAsync(..., ACL_MEMCPY_HOST_TO_DEVICE, stream)` |
| RT2 Init 图构建 | `runtime/v2/graph_builder/assign_device_mem.cc:113-116` | 创建 4 输入 `SinkWeightData` |
| 动态图内静态子图 | `runtime/v2/lowering/static_compiled_graph_converter.cc:280,296` | 创建 `DavinciModelCreate` / `DavinciModelCreateV2`，最终调 `DavinciModel::Init(param)` |
| 静态图权重分配+拷贝 | `runtime/v1/graph/load/model_manager/davinci_model.cc:586-635` | `DavinciModel::InitWeightMem` 即使 `weight_ptr != 0U` 也**无条件**执行同步 `aclrtMemcpy(..., ACL_MEMCPY_HOST_TO_DEVICE)` |
| 纯静态在线加载 | `runtime/v1/graph/load/model_manager/model_manager.cc:784-860` | `LoadModelOnline` 在 `ExternalAllocatorMalloc` 后把 `graph_node->GetConstMemoryBase()` 写入 `param.weight_base`；`TryUnloadModel`（`graph_manager.cc:2634-2640`）仅释放 `const_mem_block_` |
| `RtSession` | `inc/framework/runtime/rt_session.h` | 内部类，OM2 仅按不透明指针传递；RT2 lowering 已有标准 helper `bg::GetRtSession(global_data)`（`runtime/v2/graph_builder/bg_rt_session.{h,cc}`） |

---

## 3. 核心架构设计

### 3.1 共享权重控制块 `SharedDeviceWeight`

为遵守 `base/` 不反向依赖 `runtime/` 的分层，控制块定义在 `base/common/model/ge_root_model.h`（或同目录独立轻量头文件）：

```cpp
struct SharedDeviceWeight {
  void *addr{nullptr};
  size_t size{0U};
  uint32_t device_id{0U};
  std::atomic<bool> copy_done{false};
  std::mutex init_mutex;
  std::function<void(void *, uint32_t)> free_func;

  ~SharedDeviceWeight() {
    if (addr != nullptr && free_func != nullptr) {
      free_func(addr, device_id);
      addr = nullptr;
    }
  }

  bool IsReady(size_t required_size) const {
    return copy_done.load(std::memory_order_acquire) && addr != nullptr && size >= required_size;
  }

  void MarkCopyDone() {
    copy_done.store(true, std::memory_order_release);
  }
};
```

- 在 `GeRootModel` 增加：
  - `std::shared_ptr<SharedDeviceWeight> shared_device_weight_;`
  - `void EnableSharedDeviceWeight()`（幂等：若为空则 `MakeShared<SharedDeviceWeight>()`；加 `model_ids_mutex_` 保护）
  - `std::shared_ptr<SharedDeviceWeight> GetSharedDeviceWeight() const`（加 `model_ids_mutex_` 保护返回拷贝）
- 在 `GeRootModel::Fork()`（`ge_root_model.cc:809-831`）中浅拷贝：
  `ge_root_model->shared_device_weight_ = this->shared_device_weight_;`
- **仅在 JIT 路径开启**：在 `JitExecutor::Compile` 与 `JitExecutor::CompileAndLoad` 首次编译完 origin `instance_id` 后、`Fork`/`Load` 之前调用 `compile_context_.EnableSharedDeviceWeight(instance_id)` → `graph_manager_.EnableSharedDeviceWeight(instance_id)` → `origin_root_model->EnableSharedDeviceWeight()`。
  - **关键时序**：必须放在 **Compile 完成之后、首次 Load 之前**。这样即使调用方先调 `CompileGraph`，然后由另一个 `JitExecutor` 抢先 `Fork` 再 `Load`，origin 和所有 forked `GeRootModel` 也共享同一个 `SharedDeviceWeight` 控制块；同时非 JIT 模型保持 `shared_device_weight_ == nullptr`，零行为影响。
- **内存分配与释放来源（解耦 `CachingMemAllocator`）**：
  - 由 `runtime/v1/` 侧分配：
    ```cpp
    auto &mem_instance = MemManager::Instance().MemInstance(RT_MEMORY_HBM);
    void *ptr = mem_instance.MallocMemory("jit_shared_weight", required_size, device_id);
    ```
  - 绑定 `free_func` 时显式切换并恢复设备上下文（参考 `runtime/v1/graph/execute/model_executor.cc:553-556`），并显式传入 `dev_id`（符合 `memory-constraints.md`）：
    ```cpp
    shared_weight->free_func = [](void *mem, uint32_t dev_id) {
      const aclError set_ret = aclrtSetDevice(static_cast<int32_t>(dev_id));
      (void)MemManager::Instance().MemInstance(RT_MEMORY_HBM).FreeMemory(mem, dev_id);
      if (set_ret == ACL_SUCCESS) {
        (void)aclrtResetDevice(static_cast<int32_t>(dev_id));
      }
    };
    ```
  - 注意：`free_func` 内部不要抛异常或使用 `GE_ASSERT_*` 中断析构。
- **引用保活与先同步后释放**：
  - 除 `GeRootModel` 外，`HybridModelRtV2Executor` 与 `DavinciModel` 也各持有一份 `std::shared_ptr<SharedDeviceWeight> shared_weight_holder_`（在析构期晚于模型内部资源卸载）。
  - 在 `JitExecutor::Finalize()`（`jit_executor.cc:184-198`）执行 `graph_manager_.RemoveGraph(...)` **之前**补充：
    ```cpp
    GE_ASSERT_RT_OK(aclrtSetDevice(device_id_));
    GE_ASSERT_RT_OK(aclrtSynchronizeStream(stream_));
    ```
    确保满足 `docs/zh/design/constraints/memory-constraints.md` 的“先流同步 → 再释放内存 → 最后销毁 device”顺序。

### 3.2 零 ABI 破坏的 `skip_weight_copy` 协议

1. **不修改 `OuterWeightMem` 与 `ModelLoadArg`**。
2. 在内部类 `gert::RtSession`（`inc/framework/runtime/rt_session.h`）增加两个标志及 getter/setter：
   - `bool skip_weight_copy_{false};`（`SetSkipWeightCopy` / `IsSkipWeightCopy`）
   - `bool sync_init_streams_{false};`（`SetSyncInitStreams` / `IsSyncInitStreams`）
3. RT2 Init 图通过可选末尾输入消费 `skip_weight_copy`（对既有 4 输入/17 输入/9 输入调用和 OM2 完全向后兼容）：
   - 新增极简 Kernel `GetSkipWeightCopy`（输入 `RtSession *`，输出 `bool`）。
   - 在 `runtime/v2/graph_builder/assign_device_mem.cc` 提供 helper `GetSkipWeightCopyHolder(LoweringGlobalData &global_data)`，复用 `bg::GetRtSession(global_data)` 在 `OnInitRoot` 构造 `GetSkipWeightCopy` 节点（通过 `global_data.GetOrCreateUniqueValueHolder("SkipWeightCopy", ...)` 去重）。
   - **仅当 `!global_data.IsForOm2()` 时**，将该输出作为**可选末尾输入**追加到：
     1. `SinkWeightData`（`kSkipWeightCopy = 4`）
     2. `DavinciModelCreate`（`kSkipWeightCopy = kDavinciModelCreateInputEnd`）
     3. `DavinciModelCreateV2`（末尾新增可选输入，注意与 `kDavinciModelCreateV2OuterFmMemIndex = 8U` 保持不冲突）
   - Kernel 侧统一按 `context->GetInputNum() > idx` 读取，缺失或指针为空时默认 `false`。
   - **注意**：`GetSkipWeightCopy` 节点只在非 OM2 的在线 RT2 执行图中出现，不写入 `special_kernel_rules.cc`。

### 3.3 RT2 首次加载跨流可见性屏障

`SinkWeightData`（`memory_copy.cc:686`）在对应 `logic_stream_id` 的流上执行异步 `aclrtMemcpyAsync`。因此**仅同步 `streams[0]` 不足以覆盖多流 Init 拷贝**。

在 `ModelV2Executor::Load()`（`runtime/v2/core/model_v2_executor.cc:251-278`）：
- 将 `SpecifyArgsInputs` 改为可通过输出参数返回 `TypedContinuousVector<aclrtStream> *&streams`。
- 在 `init_executor.Execute(...)` 返回 `SUCCESS` 后，若 `load_arg.rt_session != nullptr && load_arg.rt_session->IsSyncInitStreams()`：
  - 遍历 `streams->GetSize()`，对每个非空且未重复的 `aclrtStream` 调用 `GE_ASSERT_RT_OK(aclrtSynchronizeStream(s))`。
  - 只有全部流同步成功，`Load()` 才返回 `SUCCESS`，调用方才允许 `shared_weight->MarkCopyDone()`。

---

## 4. 逐文件修改清单

### 4.1 `base/common/model/ge_root_model.{h,cc}`
- 新增 `SharedDeviceWeight` 结构体与 `shared_device_weight_` 成员、`EnableSharedDeviceWeight()`、`GetSharedDeviceWeight() const`。
- `GeRootModel::Fork()` 拷贝 `shared_device_weight_`。

### 4.2 `compiler/graph/manager/graph_manager.{h,cc}` & `api/session/jit_execution/compile_context.{h,cc}` & `api/session/jit_execution/jit_executor.cc`
- `GraphManager::EnableSharedDeviceWeight(uint32_t graph_id)`：查 `GraphNode` → 取 `GeRootModel` → 调 `EnableSharedDeviceWeight()`。
- `CompileContext::EnableSharedDeviceWeight(uint32_t graph_id)`：转发至 `graph_manager_`。
- `JitExecutor::Compile` 与 `JitExecutor::CompileAndLoad`：首次编译 origin `instance_id` 成功后、首次 `Load` 之前调用 `compile_context_.EnableSharedDeviceWeight(instance_id)`。
- `JitExecutor::Finalize`：在 `RemoveGraph` 循环前补充 `aclrtSetDevice(device_id_)` 与 `aclrtSynchronizeStream(stream_)`。

### 4.3 `inc/framework/runtime/rt_session.h`
- 新增 `bool skip_weight_copy_{false};`、`bool sync_init_streams_{false};` 及对应 `Set*` / `Is*` 方法。

### 4.4 `inc/graph_metadef/common/ge_common/ge_types.h`
- 在 `struct ModelParam`（L330 附近）末尾新增 `bool skip_weight_copy{false};`（所有构造函数默认初始化为 `false`）。

### 4.5 `runtime/v2/kernel/memory/sink_weight_assigner.{h,cc}`
- 新增 `GetSkipWeightCopy` Kernel 并用 `REGISTER_KERNEL(GetSkipWeightCopy)` 注册：
  - 输入：`RtSession *`；输出：`bool`。
  - 实现：`*out = (rt_session != nullptr) && rt_session->IsSkipWeightCopy();`

### 4.6 `runtime/v2/graph_builder/assign_device_mem.{h,cc}`
- 新增 `AssignDeviceMem::GetSkipWeightCopy(LoweringGlobalData &global_data)`（`OnInitRoot` + `bg::GetRtSession(global_data)` + `GetOrCreateUniqueValueHolder`）。
- `SinkWeightData`（`assign_device_mem.cc:114-116`）：
  - 当 `!global_data.IsForOm2()` 时，将 `bg::HolderOnInit(AssignDeviceMem::GetSkipWeightCopy(global_data))` 作为第 5 个输入追加给 `SinkWeightData`。

### 4.7 `runtime/v2/kernel/common_kernel_impl/memory_copy.{h,cc}`
- `SinkWeightDataInputs` 末尾新增 `kSkipWeightCopy`（或保留 `kNum` 不影响旧 4 参数 UT，单独定义 `constexpr size_t kSinkWeightDataSkipCopyIdx = 4U;`——**推荐保留 `kNum = 4` 以避免破坏存量 UT 使用 `kNum` 构造 4 输入 context**，只在 `SinkWeightData` 实现中检查 `context->GetInputNum() > kSinkWeightDataSkipCopyIdx`）。
- `SinkWeightData`（`memory_copy.cc:666-695`）：
  - 若 `skip_copy == true`，跳过 `aclrtMemcpyAsync`，仍输出 `*device_gtd = GertTensorData{dest_addr, src_size, device_gtd->GetPlacement(), *stream_id}`。

### 4.8 `runtime/v2/lowering/static_compiled_graph_converter.cc` & `runtime/v2/kernel/known_subgraph/davinci_model_kernel.{h,cc}`
- 在 `CreateDavinciModelOnInitRoot`（`static_compiled_graph_converter.cc:270-297`）中：
  - 当 `!global_data.IsForOm2()` 时，将 `bg::HolderOnInit(AssignDeviceMem::GetSkipWeightCopy(global_data))` 作为可选末尾输入分别追加到 `DavinciModelCreate`（index = `kDavinciModelCreateInputEnd`）和 `DavinciModelCreateV2`（index = `kDavinciModelCreateV2OuterFmMemIndex + 1U`）。
- 在 `DavinciModelCreate`（`davinci_model_kernel.cc:240-285`）和 `DavinciModelCreateV2`（`davinci_model_kernel.cc:477-505`）中：
  - 安全读取可选末尾 `bool` 输入，赋值给 `param.skip_weight_copy`。
  - **注意**：`DavinciModelCreate` / `DavinciModelCreateV2` 中 `DavinciModel` 创建时若存在 `weight_tensor->GetAddr()`，其 `param.weight_base` 来自共享权重区的子偏移地址（由 `AssignWeightMemory` 切分），必须保证只有当 `weight_ptr != 0U && skip_weight_copy` 时才跳过拷贝。

### 4.9 `runtime/v2/core/model_v2_executor.{h,cc}`
- `SpecifyArgsInputs` 透出 `TypedContinuousVector<aclrtStream> *&streams`（不改变对外公开接口）。
- `ModelV2Executor::Load`（`model_v2_executor.cc:251-278`）：在 `init_executor.Execute()` 成功后，若 `load_arg.rt_session != nullptr && load_arg.rt_session->IsSyncInitStreams()`，同步 `streams` 中所有非空且去重后的 stream。

### 4.10 `runtime/v1/hybrid/executor/hybrid_model_rt_v2_executor.{h,cc}`
- 增加成员 `std::shared_ptr<ge::SharedDeviceWeight> shared_weight_holder_;`。
- 在 `InitModelArgsAndLoad()`（`hybrid_model_rt_v2_executor.cc:1622-1636`）中实现双检协议：
  1. 取出 `ge_root_model = model_->ge_root_model_`、`shared_weight = ge_root_model->GetSharedDeviceWeight()`、`required_weight_size = static_cast<size_t>(ge_root_model->GetWeightSize())`。
  2. **Pipeline 边界保护**：如果 `IsGraphStagePartitioned` 为真（当前走 `RtV2PipelineExecutor`），2A 阶段先跳过共享并打 `GELOGI` 日志，避免误共享不同 stage 独立偏移的权重。
  3. 当 `shared_weight != nullptr && required_weight_size > 0U`：
     - 保存 `shared_weight_holder_ = shared_weight;`。
     - **快速复用分支**：若 `shared_weight->IsReady(required_weight_size)`：
       - `load_args.outer_weight_mem = {shared_weight->addr, shared_weight->size};`
       - `run_ctx_.session_.SetSkipWeightCopy(true);`
       - `run_ctx_.session_.SetSyncInitStreams(false);`
       - 直接调用 `executor_->Load(model_args, load_args)`。
     - **慢路径首次初始化**：加 `std::lock_guard<std::mutex> lock(shared_weight->init_mutex);` 二次检查 `IsReady(required_weight_size)`：
       - 若仍未就绪：若 `shared_weight->addr == nullptr`，用 `MemManager::Instance().MemInstance(RT_MEMORY_HBM).MallocMemory("jit_shared_weight", required_weight_size, run_ctx_.device_id_)` 分配并设置 `addr` / `size` / `device_id` / `free_func`；若分配失败直接返回错误（保持 `copy_done == false`）。
       - 设置 `load_args.outer_weight_mem = {shared_weight->addr, shared_weight->size}`，`SetSkipWeightCopy(false)`，`SetSyncInitStreams(true)`。
       - 执行 `const auto ret = executor_->Load(model_args, load_args);`。
       - **仅当 `ret == ge::GRAPH_SUCCESS`** 时调用 `shared_weight->MarkCopyDone()`（失败则保持 `copy_done == false`，保留已分配的 `addr` 供重试或析构释放）。
     - 若二次检查发现已就绪，按快速复用分支设置 `skip_weight_copy = true`、`sync_init_streams = false` 再 `Load`。
  4. 结束前（或 RAII guard）恢复 `run_ctx_.session_.SetSkipWeightCopy(false); SetSyncInitStreams(false);`，避免污染后续逻辑。

### 4.11 `runtime/v1/graph/load/model_manager/davinci_model.{h,cc}` & `model_manager.cc`
- `davinci_model.h`：
  - 新增 `void SetSharedWeightHolder(const std::shared_ptr<SharedDeviceWeight> &holder);` 与成员 `std::shared_ptr<SharedDeviceWeight> shared_weight_holder_;`。
- `davinci_model.cc`（`InitWeightMem`, L586-635）：
  - 在 L625 `aclrtMemcpy` 前增加条件：
    ```cpp
    if (weight_ptr != 0U && skip_weight_copy) {
      GELOGI("Skip H2D copy for shared weight mem, addr[0x%" PRIx64 "], size[%zu bytes]", weights_mem_base_,
             weights_size);
    } else {
      GE_CHK_ACL_RET(aclrtMemcpy(ValueToPtr(weights_mem_base_), weights_size, ge_model_->GetWeightData(), weights_size,
                                 ACL_MEMCPY_HOST_TO_DEVICE));
      GELOGI("copy weights data to device");
    }
    ```
  - **关键安全约束**：当 `weight_ptr == 0U`（回退内部分配）时，即使 `skip_weight_copy == true` 也**必须**执行拷贝！
  - `Init(const ModelParam &param, ...)` 将 `param.skip_weight_copy` 传给 `InitWeightMem`（加默认参数 `bool skip_weight_copy = false` 保持所有存量调用兼容）。
- `model_manager.cc`（`LoadModelOnline`, L784-860）：
  - 在 `ExternalAllocatorMalloc` 之前检查 `shared_weight = ge_root_model->GetSharedDeviceWeight()`、`weights_size = ge_model->GetWeightSize()`。
  - 若 `shared_weight != nullptr && weights_size > 0U && !graph_node->IsAppRefreshConstMemory()`：
    - **重要**：不要覆盖用户通过 `SetGraphConstMemoryBase` 设置的自定义权重内存！
    - 双检 `shared_weight->IsReady(weights_size)`：
      - 已就绪：`graph_node->SetConstMemoryBase(shared_weight->addr, shared_weight->size)`（`const_mem_block_` 保持 `nullptr`，`MallocConstMemory` 与 `TryUnloadModel` 均不会重复分配或误释放它），设 `param.skip_weight_copy = true`。
      - 首次加载：加 `shared_weight->init_mutex` 二次检查；仍未就绪则通过 `MemManager` 分配 `weights_size` 并绑定 `free_func`，调用 `graph_node->SetConstMemoryBase(addr, size)`，`param.skip_weight_copy = false`，标记 `need_mark_copy_done = true`。
    - 调用 `davinci_model->SetSharedWeightHolder(shared_weight)`。
    - `davinci_model->Init(param)` 返回 `SUCCESS` 且 `need_mark_copy_done` 为真时调用 `shared_weight->MarkCopyDone()`（`InitWeightMem` 内 `aclrtMemcpy` 为同步拷贝，返回即落盘）。
  - 注意：`ExternalAllocatorMalloc` 中 `MallocConstMemory`（`model_manager.cc:247-251`）发现 `const_mem.first != nullptr` 会直接返回 `SUCCESS`，不会重复申请。

---

## 5. 关键坑点与红线

1. **不要忘了 `total_weight_size_` 的初始化时机**：
   - 核实 `InitConstWeights`（`runtime/v2/lowering/model_converter.cc:237-298`）在首次 `ConvertGeModelToExecuteGraph`（即 `InitExecutorAndProfiler` 内）时调用 `root_model->SetWeightSize(graph_flatten_offset)`。
   - **因此必须在 `InitExecutorAndProfiler` 之后、`InitModelArgsAndLoad` 内读取 `ge_root_model->GetWeightSize()`**（不要在 `InitExecutorAndProfiler` 之前读，否则首次加载时可能是 0）。
   - 同时确认 `GeRootModel::Fork()` 在首次 `Load` 之前被调用时，如果 origin `Load` 尚未完成（`flatten_graph_ == nullptr`），Fork 实例也会自己执行 `InitConstWeights` 并写回相同的 `total_weight_size_`，两者都经 `shared_weight->init_mutex` 串行化后完全安全。
2. **绝不修改 `OuterWeightMem` 与 `ModelLoadArg`**：它们受 `static_assert(std::is_standard_layout<...>::value)` 与 OM2 代码生成约束。
3. **不要破坏 `SinkWeightDataInputs::kNum`**：保留原枚举值或核实所有 UT，防止影响已有 4 输入测试。
4. **不要把 `shared_weight` 挂在 `JitExecutor` 私有 `CachingMemAllocator` 上**：`CachingMemAllocator` 仅支持单线程且会随单个 `JitExecutor` 销毁而回收，挂上去必然 UAF。
5. **首次 Load 失败不能误置 `copy_done = true`**：只有 `Load`（含全流同步屏障）返回 `SUCCESS` 后才能 `MarkCopyDone()`；同时失败路径不要留下半初始化的脏状态。
6. **并发首载时 `init_mutex` 锁粒度**：`Load` 期间持有 `shared_weight->init_mutex` 仅阻塞同一个 GEP 的首次并发 `Load`，不阻塞其他 GEP 或已就绪的热路径。

---

## 6. 测试与验收标准

### 6.1 必补 UT（全部按 RED → GREEN 实测）
1. **RT2 Kernel UT**（`tests/ge/ut/ge/runtime/fast_v2/kernel/memory_copy_unittest.cc` & `assign_weight_mem_kernel_unittest.cc`）：
   - `SinkWeightData`：
     - 4 参数旧调用：仍执行 `aclrtMemcpyAsync`（向后兼容）。
     - 5 参数 `skip_copy = false`：执行 `aclrtMemcpyAsync`。
     - 5 参数 `skip_copy = true`：mock 断言 `aclrtMemcpyAsync` 调用次数为 **0**，且输出 `GertTensorData` 地址与大小正确。
   - `GetSkipWeightCopy`：`RtSession` 为空 / `false` / `true` 三种分支返回值正确。
2. **v1 `DavinciModel::InitWeightMem` UT**（`tests/ge/ut/ge/graph/load/davinci_model_unittest.cc`）：
   - `weight_ptr != 0U && skip_weight_copy == true`：不调用 `aclrtMemcpy`，且 `DavinciModel` 析构时不释放外部权重（`is_inner_weight_base_ == false`）。
   - `weight_ptr == 0U && skip_weight_copy == true`：仍内部分配并执行 `aclrtMemcpy`（防止误跳过）。
3. **JIT 多实例共享与生命周期 UT**（`tests/ge/ut/ge/jit_execution/` 或 `fast_v2` ST/UT）：
   - 同 GEP 2 个 `JitExecutor` 先后 `Load`（分别覆盖 RT2 动态图、含静态子图的动态图、纯静态图）：
     - 两个实例的设备权重基址完全相同；
     - `MemManager` 权重分配计数为 **1**；
     - H2D 权重拷贝计数为 **1**；
     - 首次加载触发了全部 init 流的 `aclrtSynchronizeStream`。
   - **顺序无关卸载**：先卸载/析构 origin 实例，fork 实例继续执行与卸载不崩溃；最后一个实例析构后 `free_func` 恰好触发 **1 次**。
   - **边界场景**：
     - `weight_size == 0U`：不分配共享权重；
     - 用户已调 `SetGraphConstMemoryBase`：不覆盖用户权重地址；
     - 首次 `Load` 失败：`copy_done` 保持 `false`，后续重试会补做 H2D 拷贝；
     - 非 JIT 模型（未调 `EnableSharedDeviceWeight`）：完全走原有路径。

### 6.2 构建与验证命令
```bash
# 在 /home/xiebangrui/code/ge 下，加载 toolkit 环境并取消干扰环境变量
cmake --build cmake-build-gcov --target ut_jit_execution ut_fast_runtime2_test ut_libge_distinct_load_utest -j 16
(
  unset LD_LIBRARY_PATH
  unset ASCEND_OPP_PATH
  ./cmake-build-gcov/tests/ge/ut/ge/ut_jit_execution
  ./cmake-build-gcov/tests/ge/ut/ge/runtime/fast_v2/ut_fast_runtime2_test --gtest_filter="*SinkWeight*:*GetSkipWeightCopy*:*DavinciModelCreate*"
  ./cmake-build-gcov/tests/ge/ut/ge/ut_libge_distinct_load_utest --gtest_filter="*DavinciModel*Weight*"
)
# 提交前仅检查改动文件
pre-commit run --files <changed_files...>
```
> 注：如需跑通相关 OM2 回归，可追加检查 `om2` 相关的现有 ST/UT 确保 `IsForOm2() == true` 时节点端口未变。
