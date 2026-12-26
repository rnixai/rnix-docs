# Token 经济与声誉

介绍 Rnix 怎样限制智能体的 token、按 SLA 检查结果、记录智能体的表现，以及组合配合得好的技能。

---

## Token 预算

### 工作流的预算

Compose 文件可以给所有智能体设一个总预算：

```yaml
# .rnix/compose.yaml
version: "1.0"
intent: "Code review workflow"
token_budget: 50000

agents:
  analyzer:
    intent: "Analyze code quality"
    agent: "code-analyst"
    priority: high
  doc-gen:
    intent: "Generate docs"
    max_tokens: 15000
    depends_on:
      analyzer: completed
```

预算在智能体启动前按优先级一次分好：`high` 权重 10，`normal` 5，`low` 1。这个例子里 `analyzer` 分到 33,333 个 token。`doc-gen` 本来分到 16,666 个，但它自己的 `max_tokens` 更小，所以按 15,000 算。某个智能体没用完的部分不会转给别人。

### 达到上限时

| 上限 | 统计范围 | 达到之后 |
|------|----------|----------|
| `max_tokens` | 进程到目前为止的全部 token | 进程自行挂起，退出码 2 |
| `agent.yaml` 里的 `context_budget` | 单步的提示词 | Rnix 先压缩一次对话，仍然超出才自行挂起，退出码 3 |

- 挂起的进程保留已做的工作，用 `rnix resume <uuid>` 继续；在工作流里用 `rnix compose resume --node <name>`。
- 最终答案不会被丢掉：它超出上限时只会警告。
- 没设 `context_budget` 时，取 `providers.yaml` 里 `context_window` 的 90%。
- `context_budget` 对 claude、codex 等 CLI provider 不起作用，它们自己管理上下文。

### Token 计量与自动截断

Rnix 对工具结果实施每设备的 token 限制，防止单次工具调用消耗过多的上下文窗口容量。

**每设备默认限制：**

| 设备 | MaxResultTokens | 理由 |
|--------|----------------|-----------|
| `/dev/fs`（文件系统） | 5,000–25,000 | 大文件读取 |
| `/dev/shell`（Shell） | 30,000 | 详细的命令输出 |
| MCP 工具 | 25,000 | 外部服务器结果 |
| `/dev/lsp`（LSP） | 100,000 | 复杂的代码智能结果 |
| `/dev/web`（Web） | 100,000 | 网页内容 |
| `/dev/memory`（记忆） | 1,000–4,000 | 召回结果 |
| `/dev/intent`（意图） | 256–16,384 | 计划分解 |
| `/dev/skills`（技能） | 1,000 | 技能发现 |

当工具结果超过其 `MaxResultTokens` 限制时，Rnix 使用二分搜索算法截断内容（正确处理混合 ASCII 和 CJK 文本），并附加截断标记。

**Token 估算**使用双模式算法：ASCII 文本约 3.5 字符/token，CJK/非 ASCII 约 1.5 字符/token。每条消息连同工具调用名称、参数和推理输出一起计入，上下文用量反映的是真正发送的内容。

**上下文压缩**作为 token 计量的第二道防线。当 token 使用率达到可配置阈值（默认为模型上下文预算的 80%，预算取 `providers.yaml` 中的 `context_window` × 0.9，未配置时为 200k）时，Rnix 会自动压缩对话历史。默认不限制消息条数。压缩会落到阈值以下较远处（约 53%），避免下一步立刻再次触发；收益太小时直接跳过；失败一次后暂停自动压缩，直到手动压缩成功。上下文压力提示的位置不会让提供商的 prompt 缓存失效。详见 [上下文压缩](/zh/reference/syscalls#ctxcompact)。

---

## SLA

Compose 节点可以写明对结果的期望：

```yaml
version: "1.0"
intent: "List problems"
agents:
  analyzer:
    intent: "List the problems in ./src as JSON"
    agent: "code-analyst"
    sla:
      max_tokens: 3000
      max_duration_ms: 30000
      output_format: json
```

| 字段 | 达标条件 |
|------|----------|
| `max_tokens` | 节点用的 token 不超过这个数 |
| `max_duration_ms` | 用时不超过这么久 |
| `output_format` | 结果是合法的 `json`，或至少有一个标题的 `markdown` |

节点完成后才检查，不会中止节点，也不会让它失败。运行失败的节点一律算没达标。结论显示在 `rnix compose up` 的汇总里，并记到智能体名下。

---

## 智能体声誉

每个指定了智能体的进程结束时都会记录，退出码为 0 算成功。写了 `sla` 的 Compose 节点会再记一条，内容是有没有达标。

```bash
$ rnix reputation code-analyst
Agent: code-analyst
Score: 0.87
Success Rate: 93.6%
Avg Token Usage: 2,340
Avg Duration: 4200ms
Total Records: 47
Trend: stable

$ rnix reputation            # 所有智能体，分数高的在前
```

分数在 0 到 1 之间：

| 组成 | 权重 | 含义 |
|------|------|------|
| 成功率 | 70% | 成功记录所占的比例 |
| token 用量稳定 | 30% | 平均用量与最贵一次的比值 |

没有记录的智能体是 0.5 分。趋势是最近五次与全部记录的比较。

### 选择智能体

在 Compose 节点的 `candidates` 里列出几个智能体，由分数最高的执行。见 [Compose 编排](/zh/guide/compose#sla)。

---

## Skill 协同涌现

当某些 Skill 被同时加载时，它们可以产生超越各自功能的涌现能力。

### 声明协同

```yaml
# skills/security-scan/SKILL.md frontmatter
---
name: security-scan
description: "Scan for security vulnerabilities"
allowed-tools: Read Grep Bash
synergy:
  - with: code-analysis
    instruction: |
      With both security-scan and code-analysis active, you can:
      - Correlate code quality issues with security implications
      - Identify security anti-patterns in code structure
      - Generate security-annotated code review reports
---
```

### 自动检测

当智能体同时加载 `security-scan` 和 `code-analysis` 时，Rnix 自动：
1. 检测声明的协同关系
2. 将协同指令追加到系统提示词

组合的表现另外记录，见下文。

### 协同矩阵

```bash
$ rnix synergy list
SKILLS                    SUCCESS  AVG TOKENS  EXECUTIONS   VS SOLO  TOKEN GAIN  STATUS
code-analysis,security-scan  92.0%       2,100          25    +14.0%      +12.5%  recommended
```

带技能的进程结束时，Rnix 会记录这组技能的表现。`VS SOLO` 和 `TOKEN GAIN` 是组合与单独使用这些技能的比较。组合的成功率高出 10 个百分点以上时，会标为推荐。

### 对默认智能体的影响

默认智能体会挑选和任务匹配的技能。匹配程度影响最大，以前表现好的技能排名会靠前。最多加载三个。

---

## 相关文档

- [智能涌现](/zh/guide/emergence) — 声誉与协同如何驱动涌现智能
- [Compose 编排](/zh/guide/compose) — 带预算的多智能体工作流
- [自主智能体](/zh/guide/autonomous-agents) — 统一推理与干细胞分化
- [Agent 与 Skill](/zh/guide/agents-and-skills) — Agent 与 Skill 定义
- [安全](/zh/guide/security) — 自适应免疫安全
