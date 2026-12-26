# Compose 编排

用 YAML 定义多智能体工作流。依赖的智能体一完成，Compose 就启动下一个，并把结果传下去；每个智能体可以单独限制工具、token 和时间。

---

## 快速开始

```yaml
# .rnix/compose.yaml
version: "1.0"
intent: "Code review workflow"

agents:
  analyzer:
    intent: "Analyze the code quality of kernel/kernel.go"
    agent: "code-analyst"
  security:
    intent: "Look for security problems in kernel/kernel.go"
  report:
    intent: "Write one report from both analyses"
    depends_on:
      analyzer: completed
      security: completed
```

```bash
$ rnix compose up
[compose] Starting orchestration: "Code review workflow"
...
[compose] Orchestration complete

  Agent            Status     Exit   Tokens   Duration
  ──────────────── ────────── ────── ──────── ────────
  analyzer         done       0      1.2k     3.8s
  security         done       0      900      3.1s
  report           done       0      1.1k     2.5s

  Total: 3 agents | 3 succeeded | 0 failed | 0 skipped
  Tokens: 3.2k | Duration: 6.3s
```

默认读取 `.rnix/compose.yaml`，用 `-f` 指定其他文件。

---

## 调度

```mermaid
graph LR
    analyzer --> report
    security --> report

    style analyzer fill:#e1f5fe
    style security fill:#e1f5fe
    style report fill:#e8f5e9
```

- `depends_on` 里的智能体全部完成后，节点立即启动。互不依赖的节点同时运行。
- `max_parallel` 限制同时运行的数量，默认不限。
- 某个节点失败时，直接或间接依赖它的节点会被**跳过**，无关的分支照常运行。

### 上游结果

节点的系统提示词里会带上**直接**依赖的输出，每个最多 20,000 个字符：

```
## Upstream Agent Output
### analyzer output:
<analyzer 的最终回答>
```

如果还要用更早节点的结果，把它也写进 `depends_on`。

---

## 字段说明

### 顶层

| 字段 | 说明 |
|------|------|
| `version` | 必填，`"1.0"` |
| `intent` | 必填，描述整个工作流 |
| `agents` | 必填，节点名到节点的映射 |
| `model`、`provider`、`reasoning_effort` | 所有节点的默认值 |
| `tools` | 没有单独写 `tools` 的节点使用的工具限制 |
| `token_budget` | 所有节点共用的 token 总量，见 [Token 预算](#token-预算) |
| `max_parallel` | 最多同时运行几个节点；`0` 或不写表示不限 |

### 节点

| 字段 | 说明 |
|------|------|
| `intent` | 必填，任务内容 |
| `agent` | 使用的智能体定义。不写时，如果有和节点同名的智能体就用它 |
| `model`、`provider`、`reasoning_effort` | 覆盖默认值 |
| `depends_on` | `<节点>: completed` 的映射 |
| `skills` | 在智能体自带技能之外额外加载的技能。只增加说明，不改变可用的工具。技能没有安装时节点失败 |
| `tools` | 节点只能使用这些工具，见[工具限制](#工具限制) |
| `max_tokens` | token 上限，达到后节点自行挂起 |
| `timeout_ms` | 整个节点的时限，暂停的时间也算在内。到时没完成就停止，算作失败 |
| `priority` | `high`、`normal` 或 `low`，决定分到多少 `token_budget` |
| `candidates` | 候选智能体，由记录最好的一个执行，见 `rnix reputation` |
| `sla` | 完成后检查的期望，见 [SLA](#sla) |

::: warning 未知字段会报错
写错或不存在的字段会让文件无法加载。以 `x-` 开头的名字留给你自己用，例如放 YAML 锚点。`context_budget` 从来没有生效过，请改用 `max_tokens`。
:::

---

## 工具限制

```yaml
version: "1.0"
intent: "Review without changing anything"
tools: [Read, Grep, Glob]
agents:
  reviewer:
    intent: "Review the changes in ./src"
  fixer:
    intent: "Fix what the reviewer found"
    tools: [Read, Edit, Bash]
    depends_on:
      reviewer: completed
```

限制只能减少工具：智能体定义不允许的工具仍然不能用，子智能体也会继承限制。工具名写错会报错。

claude、codex 等 CLI provider 使用自己的工具，**不受**这个限制约束。

---

## Token 预算

```yaml
version: "1.0"
intent: "Analysis on a budget"
token_budget: 50000
agents:
  critical:
    intent: "Analyze the core module"
    priority: high
  helper:
    intent: "Summarize the README"
    priority: low
    max_tokens: 5000
```

预算在启动前按优先级分给各节点。节点自己也写了 `max_tokens` 时，取两者中较小的。见 [Token 经济](/zh/guide/token-economy)。

---

## SLA

```yaml
version: "1.0"
intent: "Analysis with expectations"
agents:
  analyzer:
    intent: "List the problems in ./src as JSON"
    candidates: [code-analyst, reviewer]
    sla:
      max_tokens: 3000
      max_duration_ms: 30000
      output_format: json    # json 或 markdown
```

节点完成后检查 SLA，结论显示在汇总里，并计入智能体的记录，`candidates` 就按这个记录选择。没达到 SLA 不会让节点失败；要硬性限制，用 `max_tokens` 和 `timeout_ms`。

---

## 节点失败时

| 情况 | 结果 |
|------|------|
| 退出码不是 0 | 节点失败，依赖它的节点跳过 |
| 超过 `timeout_ms` | 进程停止，节点失败 |
| 达到 token 上限或上下文已满 | 节点挂起，可以继续 |

失败的节点不会自动重试。汇总里会写明原因，节点挂起时还会给出继续的命令：

```bash
rnix compose resume --node analyzer
```

它从历史记录继续这个节点的进程，然后运行依赖它的节点。已完成的节点不会重跑。

| 参数 | 说明 |
|------|------|
| `--node` | 要恢复的节点（必填） |
| `--fork` | 在新进程里继续，保留原进程 |
| `--from-step <n>` | 先丢弃第 `n` 步之后的历史 |
| `--dry-run` | 只显示计划 |
| `--wait-timeout <d>` | 最多等待这么久 |

---

## 命令

```bash
rnix compose up                    # 运行 .rnix/compose.yaml
rnix compose up -f my-flow.yaml    # 运行其他文件
rnix compose up --json             # JSON 输出
rnix compose down                  # 停止由这个文件启动的智能体
rnix compose resume --node <name>  # 继续失败或挂起的节点
```

`rnix compose down` 和 `resume` 只处理由同一个 compose 文件启动的进程。

---

## 相关文档

- [AgentShell](/zh/guide/agentshell) — 用脚本编排
- [意图系统](/zh/guide/intent-system) — 由 LLM 规划子任务
- [Token 经济](/zh/guide/token-economy) — 预算与信誉
- [监控](/zh/guide/monitoring) — 用 rnix top 实时查看进程
