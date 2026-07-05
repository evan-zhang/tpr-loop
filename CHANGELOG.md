# Changelog — TPR Loop Engine

All notable changes to TPR Loop Engine will be documented in this file.

TPR Loop was split from [TPR Framework](https://github.com/evan-zhang/tpr-framework) v3.1.0.

## [3.1.0] — 2026-07-05

### Changed
- **Repo split**: TPR Loop Engine 分拆为独立仓库 `evan-zhang/tpr-loop`
- 从 `tpr-framework` v3.1.0 拆分，保留 Ralph Loop 核心引擎 + 桥接规范
- SKILL.md 重写为独立入口，不再依赖 TPR Framework 的方法论文档
- README.md 重写，面向独立用户

### Preserved (from tpr-framework v3.1.0)
- `ralph/` 完整目录（SKILL.md、scripts、references）
- `references/tpr-bridge-protocol.md` 桥接规范
- 三种执行模式：Guided / Executor / Autonomous
- state.json 状态机 + 机械验证机制

### Removed
- TPR 方法论文档（definition, cognitive, execution, grv-standard, battle-protocol 等）
- 项目模板（templates/）
- 设计日志（design/）
- 安装与同步文档（setup-and-sync, setup）

---

## History (pre-split)

TPR Loop 的历史版本在拆分前属于 `tpr-framework` 的一部分，详见：
https://github.com/evan-zhang/tpr-framework/blob/main/CHANGELOG.md
