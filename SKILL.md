---
name: tpr-loop
description: >
  TPR Loop Engine — 持续执行 + 循环验证的 AI 自主执行协议。
  三种模式：引导执行（Guided）、执行者（Executor）、自主者（Autonomous）。
  每次迭代全新上下文 + state.json 状态持久化 + 机械验证。
  适用场景：多阶段任务（预计 > 10 分钟）、需要循环执行的复杂项目、GRV 方案落地实施。
  不适用：简单一次性任务、5 分钟内可完成的工作。
  触发词：Ralph Loop、持续执行、循环执行、Loop Engine
---

> **📌 来源与反馈**
>
> 本 Skill 由 [tpr-loop](https://github.com/evan-zhang/tpr-loop) 开源项目维护。
> 从 [tpr-framework](https://github.com/evan-zhang/tpr-framework) v3.1.0 拆分而来。
>
> 反馈与 Issue：https://github.com/evan-zhang/tpr-loop/issues

# TPR Loop Engine v3.1.0

## TPR Loop 是什么

**TPR Loop = 持续执行 + 循环验证的 AI 自主执行协议。**

一套让 AI Agent 从"一次性执行"升级到"持续迭代直到完成"的执行引擎。基于 Geoffrey Huntley 的 [Ralph Loop](https://ghuntley.com/loop/) 模式，专为多阶段、需要反复验证的复杂任务设计。

### 核心理念

1. **每次迭代全新上下文** — 避免长对话导致的上下文污染和注意力稀释
2. **机械验证而非自评** — 用脚本 exit code / diff / 测试结果判定完成，不用 AI 自说自话
3. **状态持久化** — `state.json` 记录进度、blockers、决策，跨重启可恢复
4. **有限重试 + 自动回退** — 失败不无限循环，超阈值自动回退或升级

---

## 三种执行模式

### 引导执行模式（Guided）

用户只给目标，AI 自动生成 PROMPT + checklist + verify.sh，用户确认后执行。

**适用**：用户清楚目标但不想手写 checklist。

### 执行者模式（Executor）

人定义 checklist，AI 按清单逐条执行并验证。

**适用**：GRV/Battle 已产出明确的 checklist，AI 按单执行。

### 自主者模式（Autonomous）

人只给目标，AI 自主规划、执行、验证、记录全过程。

**适用**：目标清晰但路径需要 AI 探索的开放任务。

### 模式选择决策树

```
目标是否可拆解为明确 checklist？
  ├─ 是 → 执行者模式
  └─ 否 → AI 能否自行规划路径？
      ├─ 能 → 自主者模式
      └─ 用户想先看 AI 规划 → 引导执行模式
```

---

## 核心机制

### 每次迭代全新上下文

传统 Agent 执行：一个 session 跑到底，上下文越来越长，后期质量下降。

TPR Loop：每轮迭代 spawn 一个 fresh sub-agent，只注入 `state.json` + `PROMPT.md`，完成后销毁。上下文始终干净。

### state.json 状态机

```json
{
  "task": "任务描述",
  "goal": "最终目标",
  "mode": "executor | autonomous | guided",
  "checklist": [
    { "id": "001", "text": "步骤描述", "status": "pending|in_progress|done|failed" }
  ],
  "blockers": [],
  "decisions": [],
  "iteration": 0,
  "maxIterations": 20
}
```

### 机械验证

每条 checklist 完成判定不靠 AI 自评，而是靠：
- 脚本 exit code（`exit 0` = 通过）
- 文件 diff（产出与预期对比）
- 测试套件（`pytest`/`jest`/`cargo test` 等）

---

## 安装

### 前提条件

| 依赖 | 要求 |
|------|------|
| OpenClaw（或其他支持 sub-agent 的平台） | 已安装并正常运行 |
| Bash | macOS / Linux 自带 |
| AI 执行器 | Claude Code、Codex、或 OpenClaw sub-agent |
| Git | 已安装 |

### 安装步骤

```bash
# 克隆到 OpenClaw skills 目录
git clone https://github.com/evan-zhang/tpr-loop.git ~/.openclaw/skills/tpr-loop
```

验证安装：

```bash
ls ~/.openclaw/skills/tpr-loop/SKILL.md
bash ~/.openclaw/skills/tpr-loop/ralph/scripts/ralph-loop.sh --help
```

---

## 与 TPR Framework 的关系

TPR Loop 是 [TPR Framework](https://github.com/evan-zhang/tpr-framework) 的可选执行引擎。

TPR Framework 的 Implementation 阶段（Phase 4）可以选择：

| 模式 | 需要 TPR Loop | 适用场景 |
|------|--------------|---------|
| Mode A：手动 checklist | ❌ | 简单任务，步骤已知 |
| Mode B：TPR Loop 持续执行 | ✅ | 复杂任务，多阶段，需要循环验证 |
| Mode C：其他 coding agent | ❌ | 一次性执行 |

**桥接规范**：TPR Battle 通过后，GRV → `state.json` + `PROMPT.md` → TPR Loop 接管执行。详见 `references/tpr-bridge-protocol.md`。

---

## 按需加载指引

| 场景 | 读取 |
|------|------|
| 理解循环执行协议 | `ralph/SKILL.md` |
| GRV → state.json 桥接 | `references/tpr-bridge-protocol.md` |
| 执行者 prompt 模板 | `ralph/references/prompt-template-executor.md` |
| 自主者 prompt 模板 | `ralph/references/prompt-template-autonomous.md` |
| 反模式参考 | `ralph/references/anti-patterns.md` |
| Goal vs Ralph 对比 | `ralph/references/goal-vs-ralph.md` |
| 验证脚本模板 | `ralph/references/verify-template.sh` |
| state.json 示例（执行者） | `ralph/references/state-example-executor.json` |
| state.json 示例（自主者） | `ralph/references/state-example-autonomous.json` |
