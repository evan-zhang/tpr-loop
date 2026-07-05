# TPR Loop Engine

<div align="center">
  <img src="https://img.shields.io/badge/OpenClaw-Skill-blue.svg" alt="OpenClaw Skill">
  <img src="https://img.shields.io/badge/version-3.1.0-green.svg" alt="Version 3.1.0">
</div>

> **持续执行 + 循环验证的 AI 自主执行协议。**

TPR Loop 是一个开源的 AI Agent 执行引擎，基于 [Geoffrey Huntley 的 Ralph Loop](https://ghuntley.com/loop/) 模式。它让 AI 从"一次性执行"升级到"持续迭代直到完成"——每轮迭代全新上下文，状态跨重启持久化，完成判定靠机械验证而非 AI 自评。

从 [TPR Framework](https://github.com/evan-zhang/tpr-framework) v3.1.0 拆分而来，可作为独立执行引擎使用，也可与 TPR Framework 无缝集成。

---

## 核心特性

- **三种执行模式** — 引导执行（Guided）/ 执行者（Executor）/ 自主者（Autonomous）
- **每次迭代全新上下文** — 避免 long-context 质量下降
- **state.json 状态持久化** — 跨重启可恢复
- **机械验证** — 脚本 exit code / diff / 测试套件判定完成
- **有限重试 + 自动回退** — 失败超阈值自动回退或升级

---

## 安装

```bash
git clone https://github.com/evan-zhang/tpr-loop.git ~/.openclaw/skills/tpr-loop
```

验证：

```bash
bash ~/.openclaw/skills/tpr-loop/ralph/scripts/ralph-loop.sh --help
```

### 前提条件

| 依赖 | 要求 |
|------|------|
| OpenClaw 或其他 sub-agent 平台 | 已安装 |
| Bash | macOS / Linux 自带 |
| AI 执行器 | Claude Code / Codex / OpenClaw sub-agent |

---

## 快速开始

### 场景 1：独立使用（不依赖 TPR Framework）

告诉你的 Agent：

> "用 Ralph Loop 完成 [任务描述]"

Agent 会：
1. 确认目标和验收标准
2. 选择执行模式（guided/executor/autonomous）
3. 生成 checklist + verify 脚本
4. 循环执行直到完成

### 场景 2：与 TPR Framework 集成

TPR Framework 的 Battle 通过后：

1. GRV → `state.json`（自动转换 checklist）
2. 生成 `PROMPT.md`（注入 GRV 上下文）
3. 启动 TPR Loop 执行

详见 `references/tpr-bridge-protocol.md`。

---

## 三种模式

### 引导执行（Guided）

```
用户：我要构建一个文档网站
Agent：我帮你规划了以下 checklist，确认后开始执行...
用户：开始
Agent：[循环执行直到完成]
```

### 执行者（Executor）

```
用户提供 checklist（如来自 GRV 的 KR）
Agent 按清单逐条执行 + 验证
失败 > 2 次 → 回退 + 记录 blocker
```

### 自主者（Autonomous）

```
用户只给目标
Agent 自行规划路径、执行、验证、记录
适合探索性任务
```

---

## 文件结构

```
tpr-loop/
├── SKILL.md                              ← 入口（Agent 自动加载）
├── README.md                             ← 本文件
├── CHANGELOG.md                          ← 版本历史
├── CONTRIBUTING.md                       ← 贡献指南
├── VERSION                               ← 版本号
├── ralph/                                ← 核心引擎
│   ├── SKILL.md                          ← 循环执行协议详解
│   ├── scripts/
│   │   ├── ralph-loop.sh                 ← 主循环脚本
│   │   └── init-state.sh                 ← 状态初始化
│   └── references/
│       ├── prompt-template-executor.md   ← 执行者 prompt 模板
│       ├── prompt-template-autonomous.md ← 自主者 prompt 模板
│       ├── state-example-executor.json   ← state.json 示例
│       ├── state-example-autonomous.json
│       ├── verify-template.sh            ← 验证脚本模板
│       ├── anti-patterns.md              ← 反模式参考
│       ├── goal-vs-ralph.md              ← Goal vs Ralph 对比
│       ├── tpr-bridge-protocol.md        ← TPR 桥接规范
│       ├── v3-proposal.md                ← v3 设计提案
│       └── v3-proposal-reviewed.md       ← v3 评审记录
├── references/
│   └── tpr-bridge-protocol.md            ← TPR ↔ Loop 桥接规范
└── scripts/
    └── check-update.sh                   ← 更新检查脚本
```

---

## 常见问题

| 问题 | 回答 |
|------|------|
| 和 TPR Framework 是什么关系 | TPR Loop 是 TPR Framework Phase 4 的可选执行引擎，拆分独立维护 |
| 不装 TPR Framework 能用吗 | 能，TPR Loop 可独立使用 |
| 需要什么 AI 执行器 | Claude Code、Codex、或任何支持 sub-agent 的平台 |
| state.json 在哪 | 默认在项目目录下，可自定义路径 |
| 失败了怎么办 | 自动重试 2 次，仍失败则回退 + 记录 blocker，等用户决策 |

---

## 反馈与贡献

- **提交 Issue**：https://github.com/evan-zhang/tpr-loop/issues
- **贡献指南**：参见 [CONTRIBUTING.md](CONTRIBUTING.md)
- **上游项目**：[TPR Framework](https://github.com/evan-zhang/tpr-framework)

---

## 致谢

- [Geoffrey Huntley](https://ghuntley.com/loop/) — Ralph Loop 原始模式
- [TPR Framework](https://github.com/evan-zhang/tpr-framework) — 上游方法论

---

## 许可

MIT License
