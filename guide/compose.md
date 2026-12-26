# Compose Orchestration

Define multi-agent workflows in YAML. Compose starts each agent as soon as the agents it depends on are done, passes results on, and can limit tools, tokens, and time per agent.

---

## Quick Start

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

The file is `.rnix/compose.yaml` unless you name another one with `-f`.

---

## Scheduling

```mermaid
graph LR
    analyzer --> report
    security --> report

    style analyzer fill:#e1f5fe
    style security fill:#e1f5fe
    style report fill:#e8f5e9
```

- An agent starts as soon as every agent in its `depends_on` has completed. Agents without a dependency on each other run at the same time.
- `max_parallel` limits how many agents run at once. The default is no limit.
- When an agent fails, the agents that depend on it, directly or indirectly, are **skipped**. Independent branches go on.

### Results of Upstream Agents

An agent gets the output of its **direct** dependencies in its system prompt, up to 20,000 characters for each:

```
## Upstream Agent Output
### analyzer output:
<the final answer of analyzer>
```

To use the result of an earlier agent as well, list it in `depends_on`.

---

## File Reference

### Top Level

| Field | Description |
|-------|-------------|
| `version` | Required, `"1.0"` |
| `intent` | Required. Describes the workflow |
| `agents` | Required. Map of node name to node |
| `model`, `provider`, `reasoning_effort` | Defaults for all nodes |
| `tools` | Tool limit for nodes without their own `tools` |
| `token_budget` | Tokens shared by all nodes, see [Token Budget](#token-budget) |
| `max_parallel` | How many nodes may run at once; `0` or unset means no limit |

### Nodes

| Field | Description |
|-------|-------------|
| `intent` | Required. The task |
| `agent` | Agent definition to use. Without it, an agent with the name of the node is used if there is one |
| `model`, `provider`, `reasoning_effort` | Override the defaults |
| `depends_on` | Map of `<node>: completed` |
| `skills` | Skills loaded in addition to those of the agent. They add instructions and do not change which tools it may use. A skill that is not installed fails the node |
| `tools` | The only tools the node may use, see [Tool Limits](#tool-limits) |
| `max_tokens` | Token limit. The node suspends itself when it is reached |
| `timeout_ms` | Time limit for the whole run of the node, pauses included. A node that is not done by then is stopped and counts as failed |
| `priority` | `high`, `normal` or `low`: its share of `token_budget` |
| `candidates` | Agent names to choose from. The one with the best record runs, see `rnix reputation` |
| `sla` | Expectations that are checked afterwards, see [SLA](#sla) |

::: warning Unknown fields are errors
A misspelled or unknown field stops the file from loading. Names that start with `x-` are yours to use, for example for YAML anchors. `context_budget` never had an effect; use `max_tokens`.
:::

---

## Tool Limits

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

A limit can only take tools away: what the agent definition does not allow stays forbidden, and sub-agents inherit the limit. An unknown tool name is an error.

CLI providers such as claude and codex run their own tools and are **not** bound by it.

---

## Token Budget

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

The budget is divided among the nodes by priority before they start. A node with its own `max_tokens` gets the smaller of the two. See [Token Economy](/guide/token-economy).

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
      output_format: json    # json or markdown
```

The SLA is checked when the node is done. The verdict appears in the summary and counts towards the record of the agent, which is what `candidates` goes by. Missing it does not fail the node; use `max_tokens` and `timeout_ms` for hard limits.

---

## When a Node Fails

| Situation | Result |
|-----------|--------|
| Exit code other than 0 | Node failed, dependent nodes skipped |
| `timeout_ms` exceeded | Process stopped, node failed |
| Token limit or full context | Node suspended; it can be continued |

Failed nodes are not retried on their own. The summary shows the reason, and the command to continue a suspended node. Continue with:

```bash
rnix compose resume --node analyzer
```

This continues the process of the node from its history and then runs the nodes that depend on it. Completed nodes do not run again.

| Flag | Description |
|------|-------------|
| `--node` | Node to resume (required) |
| `--fork` | Continue in a new process and keep the original |
| `--from-step <n>` | Drop the history after step `n` first |
| `--dry-run` | Show the plan only |
| `--wait-timeout <d>` | Give up waiting after this duration |

---

## Commands

```bash
rnix compose up                    # Run .rnix/compose.yaml
rnix compose up -f my-flow.yaml    # Run another file
rnix compose up --json             # JSON output
rnix compose down                  # Stop the agents started from this file
rnix compose resume --node <name>  # Continue a failed or suspended node
```

`rnix compose down` and `resume` only touch processes started from the same compose file.

---

## Related Documentation

- [AgentShell](/guide/agentshell) — Scripting-based orchestration
- [Intent System](/guide/intent-system) — Let an LLM plan the sub-tasks
- [Token Economy](/guide/token-economy) — Budgets and reputation
- [Monitoring](/guide/monitoring) — rnix top for real-time process view
