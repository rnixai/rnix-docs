# Token Economy & Reputation

How Rnix limits the tokens of agents, checks results against an SLA, keeps a record of how well agents do, and combines skills that work well together.

---

## Token Budgets

### Budget of a Workflow

A Compose file can set one token budget for all of its agents:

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

The budget is divided once, before the agents start, by priority: `high` weighs 10, `normal` 5, and `low` 1. In this example, `analyzer` gets 33,333 tokens. `doc-gen` would get 16,666, but its own `max_tokens` is lower, so 15,000 apply. Tokens that one agent leaves unused are not passed on to others.

### What Happens at the Limit

| Limit | Counts | At the limit |
|-------|--------|--------------|
| `max_tokens` | All tokens of the process so far | The process suspends itself with exit code 2 |
| `context_budget` in `agent.yaml` | The prompt of a single step | Rnix compacts the conversation once. If that is not enough, the process suspends itself with exit code 3 |

- A suspended process keeps its work. Continue it with `rnix resume <uuid>`, or with `rnix compose resume --node <name>` in a workflow.
- A final answer is never thrown away: if it exceeds a limit, Rnix only warns.
- Without `context_budget`, 90% of the `context_window` from `providers.yaml` applies.
- `context_budget` does not apply to CLI providers such as claude and codex, which manage their context themselves.

### Token Metering & Auto-Truncation

Rnix implements per-device token limits on tool results, preventing any single tool call from consuming excessive context window capacity.

**Per-Device Default Limits:**

| Device | MaxResultTokens | Rationale |
|--------|----------------|-----------|
| `/dev/fs` (Filesystem) | 5,000–25,000 | Large file reads |
| `/dev/shell` (Shell) | 30,000 | Verbose command output |
| MCP Tools | 25,000 | External server results |
| `/dev/lsp` (LSP) | 100,000 | Complex code intelligence |
| `/dev/web` (Web) | 100,000 | Web page content |
| `/dev/memory` (Memory) | 1,000–4,000 | Recall results |
| `/dev/intent` (Intent) | 256–16,384 | Plan decomposition |
| `/dev/skills` (Skills) | 1,000 | Skill discovery |

When a tool result exceeds its `MaxResultTokens` limit, Rnix truncates the content using a binary search algorithm that correctly handles mixed ASCII and CJK text, and appends a truncation marker.

**Token Estimation** uses a dual-mode algorithm: ASCII text at ~3.5 characters per token, CJK/non-ASCII at ~1.5 runes per token. Each message is counted including its tool-call names and arguments and its reasoning output, so context usage reflects what is actually sent.

**Context Compaction** complements token metering as a second line of defense. When token usage reaches a configurable threshold (default 80% of the model's context budget — `context_window` × 0.9 from `providers.yaml`, or 200k when unset), Rnix automatically compacts the conversation history. There is no message-count limit by default. Compaction lands well below the threshold (about 53%) so it does not re-trigger on the next step, skips itself when there is little to gain, and pauses after a failure until a manual compaction succeeds. Context-pressure hints are placed so they do not invalidate the provider's prompt cache. See [Context Compaction](/reference/syscalls#ctxcompact) for details.

---

## SLA

A Compose node can state what you expect of its result:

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

| Field | Met if |
|-------|--------|
| `max_tokens` | The node used at most this many tokens |
| `max_duration_ms` | It took at most this long |
| `output_format` | The result is valid `json`, or `markdown` with at least one heading |

The check runs when the node is done and does not stop or fail it. A node that failed never meets its SLA. The verdict appears in the summary of `rnix compose up` and is recorded for the agent.

---

## Agent Reputation

Rnix records every run of a named agent, successful if the exit code is 0. For a Compose node with an `sla`, the run counts as successful if it met the SLA.

```bash
$ rnix reputation code-analyst
Agent: code-analyst
Score: 0.87
Success Rate: 93.6%
Avg Token Usage: 2,340
Avg Duration: 4200ms
Total Records: 47
Trend: stable

$ rnix reputation            # All agents, best first
```

The score is between 0 and 1:

| Part | Weight | Meaning |
|------|--------|---------|
| Success rate | 70% | Share of successful records |
| Steady token usage | 30% | Average usage compared with the most expensive run |

An agent without records has a score of 0.5. The trend compares the last five runs with all of them.

### Choosing Agents

List several agents under `candidates` in a Compose node, and the one with the best score runs. See [Compose Orchestration](/guide/compose#sla).

---

## Skill Synergy Emergence

When certain Skills are loaded together, they can produce emergent capabilities beyond their individual functions.

### Declaring Synergy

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

### Auto-Detection

When an agent loads both `security-scan` and `code-analysis`, Rnix automatically:
1. Detects the declared synergy
2. Appends synergy instructions to the system prompt

The performance of combinations is recorded separately, see below.

### Synergy Matrix

```bash
$ rnix synergy list
SKILLS                    SUCCESS  AVG TOKENS  EXECUTIONS   VS SOLO  TOKEN GAIN  STATUS
code-analysis,security-scan  92.0%       2,100          25    +14.0%      +12.5%  recommended
```

Rnix records how combinations of skills do whenever a process with skills ends. `VS SOLO` and `TOKEN GAIN` compare a combination with its skills on their own. A combination is recommended if its success rate is more than 10 percentage points higher.

### Effect on the Default Agent

The default agent picks skills that match the task. How well a skill matches counts the most, and skills that did well before move up. It loads at most three.

---

## Related Documentation

- [Intelligence Emergence](/guide/emergence) — How reputation and synergy drive emergent intelligence
- [Compose Orchestration](/guide/compose) — Multi-agent workflows with budgets
- [Autonomous Agents](/guide/autonomous-agents) — Unified reasoning and stem cell differentiation
- [Agents & Skills](/guide/agents-and-skills) — Agent and Skill definitions
- [Security](/guide/security) — Adaptive immune security
