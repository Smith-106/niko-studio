# Niko Studio — 已正式归档（Archived / Read-Only）

> **归档日期**：2026-11-29  
> **归档状态**：正式冻结只读（Archived, Read-Only）  
> **唯一现行产品主干**：`../QMAI/`（**Niko Buddy**，远端 `smith` → `Smith-106/niko-buddy`）

## 归档说明

1. **单主干收敛决策**：为避免双产品线并行导致的维护分散与特性分叉，本仓库（Niko Studio v11.x，Tauri Shell + 本地 Node/TypeScript Gateway 架构）自 2026-11-29 起停止新特性开发与发布演进，正式归档为历史只读兄弟产品线。
2. **现行主线承接**：所有桌面写作端研发、门控引擎（`Consistency P0 > Anti-AI P1 > Quality P2`）、SkillHub / WeKnora 集成、发布构建与用户冷启动验证统一收敛至 `QMAI/`（Niko Buddy）主干。
3. **资产保留边界**：`niko-studio/` 现有源码、工作区草稿与历史未跟踪实验资产按只读参考完整保留，不作删除处理；除非明确解冻重构，否则禁止在 `niko-studio/` 开启新业务开发，也禁止将 `src-ts/` Node Gateway 模式混入 `QMAI/` 直调 Tauri IPC 主链。
