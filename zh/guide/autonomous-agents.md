# 自主智能体（统一推理 + 干细胞）

Rnix 通过统一推理循环和干细胞分化机制支持自主智能体推理——智能体每步自主决策行为类型，并根据任务需求自动特化。

---

## 统一推理循环

每个 Rnix 智能体运行单一 `reasonStep` 循环。每步中，LLM 自主选择以下行为之一：

```
┌─────────────────────────────────────────┐
│           reasonStep 循环               │
│                                         │
│   LLM ──→ ActionType ──→ 执行          │
│    ▲                        │           │
│    └────── context ◄────────┘           │
│                                         │
└─────────────────────────────────────────┘
```

| 行为 | 工具 | 说明 |
|------|------|------|
| `tool_call` | `Read`、`Bash` 等 | 执行一个或多个工具 |
| `plan` | `EnterPlanMode` | 行动前写下执行计划 |
| `replan` | `Replan` | 修正当前计划 |
| `spawn` | `Agent` | 启动子进程并等待其结果 |
| `specialize` | `Skill` | 再加载一个 Skill |
| `discover_skill` | `ToolSearch` | 搜索延迟加载的 Skill |
| `complete` | `Complete` | 输出最终结果并退出（code 0） |
| `text` | — | 不带工具调用的回答，即最终答案 |

### Planning 配置

Planning 是可配置的能力，而非独立模式：

```yaml
name: my-analyst
description: "自主代码分析智能体"
planning: true              # 默认: true — LLM 可选择规划
models:
  preferred: deepseek-flash
skills:
  - code-analysis
```

- `planning: true`（默认）— LLM 有规划工具，可以先规划再执行
- `planning: false` — 没有规划工具，提示词中也没有规划指引

### 内置安全机制

- **错误返回给 LLM**：失败的工具调用会写入上下文，LLM 可以看到并调整做法
- **熔断机制**：同样的工具错误（工具路径和错误码都相同）连续出现 3 次，或错误不断累积而中间很少成功时，进程以退出码 1 结束
- **不计入熔断的错误**：`Skill`、规划和重新规划的失败，以及设备返回的「不存在」「无权限」。智能体遇到 404 改试其他 URL 不会因此受罚
- **循环检测**：判定循环的前提是**结果重复**，而不只是反复使用同一工具。两条轨道并行：细粒度（动作、工具、输入、结果，默认阈值 30）和粗粒度（动作、工具、结果，忽略输入，默认 60）。达到阈值发 `LoopDetected` 事件，达到 2 倍时以 `loop_detected` 挂起进程。警告不会注入对话。阈值在 agent 中用 `loop_threshold` / `coarse_loop_threshold` 设置，负数禁用对应轨道。结果中含时间戳或随机 ID 时永远不会重复，此时由步数、token、成本和单步超时等限制兜底

### 使命式指挥

智能体可以通过**使命式指挥（Mission Command）** 派生子智能体——只指定意图，不规定执行细节：

```
Parent → Spawn "Analyze authentication module"
           → Child decides HOW to analyze
           → Child may spawn its own children
           → Results flow back to parent context
```

子智能体运行各自的 reasonStep 循环，独立决定执行策略。父智能体会等待结果。子进程继承父进程的提供商和权限限制，派生最多 4 层。

---

## 干细胞分化

不带 `--agent` 启动进程时，Rnix 使用智能体 `stem`：它是通用智能体，自身没有 Skill，针对每个任务挑选匹配的 Skill。

### 工作原理

```
stem（没有 Skill）
         │
         │  收到意图："Analyze security vulnerabilities"
         ▼
    与已安装的 Skill 匹配
         │  → code-analysis (1.00)
         │  → security-scan (0.67)      ← 你自己写的 Skill
         ▼
    分化后的智能体
    Skills: [code-analysis, security-scan]
```

1. **匹配**：把意图中的词与每个已安装 Skill 的 `name` 和 `description` 比较。分数是意图的词在该 Skill 中出现的比例，低于 0.34 不采用。匹配的是词本身，所以中文意图找不到只有英文描述的 Skill
2. **排序**：匹配到多个 Skill 时，顺序还取决于每个 Skill 单独加载时的成功率。有 10% 的概率跳过这一步，让其他 Skill 也有机会
3. **加载**：最多加载 3 个 Skill，正文合计不超过 40 KB。它们只增加指令，不限制智能体能用的工具
4. **渐进特化**：运行过程中，智能体可以用 `Skill` 工具加载更多 Skill。如果进程此前没有工具限制，之后就只能用该 Skill 声明的工具；已有限制的进程不会因此获得更多工具
5. **分化记忆（DiffMemory）** 记住某个意图用了哪些 Skill。同一项目中用词相同的意图会直接得到同样的 Skill，不再匹配；已安装的 Skill 数量变了则重新匹配。它存放在 `~/.local/share/rnix/diffmemory/diffmemory.json`，daemon 重启后仍在

进程启动时，CLI 会显示结果：

```
[stem]   intent match: code-analysis (1.00), security-scan (0.67)
[stem]   selected: [code-analysis, security-scan]
```

没有匹配时不显示这两行，智能体不带 Skill 工作。

### 分化谱系

谱系显示进程在何时、因为什么加载了哪些 Skill。它只供观察，不影响之后的决策：

```bash
$ rnix lineage 5
Lineage for PID 5

[1] 2026-12-26 10:00:00  initial differentiation
    Skills: code-analysis, security-scan
    Trigger: "Analyze security vulnerabilities"
    Source: keyword-match
```

`Source` 为 `keyword-match`、`memory-reuse`（来自分化记忆）或 `specialize`（运行中加载）。谱系保存在内存中：请在进程运行时或结束后约一分钟内查询。

### 反馈闭环

以往的运行结果会影响之后优先选用哪些 Skill：

```
意图 → 按关键词匹配 Skill
         → 按每个 Skill 自身的成功率重新排序
            → 带着选定的 Skill 运行
               → 记录结果：所用 Skill、是否成功、token 数
                  → 下次排序时使用
```

Skill **组合**的成功率和智能体的[声誉](/zh/guide/token-economy)也会记录，用 `rnix synergy list` 和 `rnix reputation` 查看，但不影响挑选哪些 Skill。

---

## 意图驱动分解

意图系统（参见 [意图系统](/zh/guide/intent-system)）与自主智能体天然协作——它将高层意图分解为子任务 DAG，每个节点由智能体通过统一推理循环自主决定其执行方式。

```
用户意图："Refactor authentication to use JWT"
    │
    ├── [分解为子任务]
    │
    ├── analyze → 自主决定检查什么
    ├── design  → 规划架构方案，按需派生子智能体
    ├── implement → 执行工具，按需派生子智能体
    └── test    → 决定测试策略，运行验证
```

---

## 相关文档

- [智能涌现](/zh/guide/emergence) — 分化、声誉与协同如何产生涌现智能
- [意图系统](/zh/guide/intent-system) — 声明式意图分解与协调
- [Token 经济](/zh/guide/token-economy) — 预算池、声誉与协同反馈
- [安全与自愈](/zh/guide/security) — 免疫系统与能力迁移
- [智能体与 Skill](/zh/guide/agents-and-skills) — 智能体和 Skill 定义
- [Compose 编排](/zh/guide/compose) — 静态多智能体 DAG 工作流
