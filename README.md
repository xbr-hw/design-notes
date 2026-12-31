# GE 技术分析与设计方案资料库

本仓库通过 GitHub Pages 发布自包含技术分析与设计方案 HTML。原始文档保留在本地，仓库内容均为公开审订版。

## 目录约定

- `html/`：可离线阅读与 GitHub Pages 浏览的自包含 HTML（内联 CSS、JavaScript 和 SVG）。
- `md/`：Markdown 随手记录与开发指南。

## 文档索引

### HTML 文档（`html/`）

| 文档 | 范围与基线 | 状态 |
|---|---|---|
| [GE 符号化 Mod 剥离与 Guard 字节码精确求值实施计划](html/GE符号化Mod剥离与Guard字节码精确求值实施计划.html) | PR #7274：`9b3adb64c` + `7137268ac`；阶段 2 为设计草案 | 已脱敏、已审订 |
| [GE JIT 执行器核心概念关系全景图](html/GE_JIT执行器核心概念关系全景图.html) | 源码基线 `7137268ac`；模拟器仅作数量关系示意 | 已脱敏、已审订 |
| [GE AutoFuse / 符号化 JIT 代码缺陷、资源模型与性能问题剖析](html/GE_AutoFuse_JIT代码缺陷与演进问题剖析.html) | `upstream/develop (4a73a5f5a) + PR #7263 (7404a88e0)` | 已脱敏、已刷新基线（含第 10 章跨 GEP 权重复用 TODO） |

### Markdown 文档（`md/`）

| 文档 | 范围与基线 | 状态 |
|---|---|---|
| [GE JIT 1A：冷热锁分离与先编译后发布开发指南](md/GE_JIT_1A_冷热锁分离与先编译后发布开发指南.md) | `upstream/develop (4a73a5f5a) + PR #7263 (7404a88e0)` | 开发指南 |
| [GE JIT 2A：同 GEP 多实例设备权重共享开发指南](md/GE_JIT_2A_同GEP多实例设备权重共享开发指南.md) | `upstream/develop (4a73a5f5a) + PR #7263 (7404a88e0)` | 开发指南 |

## 阅读方式

- 站点首页：仓库启用 GitHub Pages 后的根地址。
- 每份 HTML 均内联 CSS、JavaScript 和 SVG，无外部脚本、字体或图片依赖。
- 中文文件名可直接通过相对路径访问，浏览器会自动处理 URL 编码。

## 内容约定

- 区分源码事实、机制推导、历史脱敏实测、估算模型和性能目标。
- 历史实测与示例参数不代表当前环境结果。
- 新增或更新文档时，必须同步更新本索引与 `index.html`，并重新执行技术、脱敏、离线和交互检查。

最近审订日期：2026-12-31。
