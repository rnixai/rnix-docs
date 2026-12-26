# Intent System

Say **what** you want. An LLM breaks the goal into sub-tasks with dependencies, and Rnix runs them, retries failures, and keeps track of the progress.

---

## Quick Start

```bash
rnix apply "Switch the auth module to JWT"
```

This starts the `orchestrator` agent, which works in three steps:

1. **Decompose** — an LLM turns the goal into sub-tasks.
2. **Confirm** — in a terminal, Rnix shows you the sub-tasks and waits for your answer.
3. **Execute** — each sub-task runs in its own process as soon as those it depends on are done.

```mermaid
graph LR
    design --> implement
    implement --> test
    implement --> docs
```

| Flag | Description |
|------|-------------|
| `-y`, `--yes` | Do not ask, start at once |
| `--json` | JSON output, does not ask either |
| `-u`, `--update <id>` | Add requirements to an existing intent |
| `--model`, `--provider` | Model and provider of the orchestrator |

### Confirmation

Rnix itself asks the question, so the agent cannot skip it. Without an answer within 5 minutes, the plan counts as rejected. Nothing runs then, and the command fails.

Without a terminal, for example in CI, sub-tasks run at once.

---

## States

| State of an intent | Meaning |
|--------------------|---------|
| `decomposing` | The LLM is planning the sub-tasks |
| `await_confirm` | Waiting for confirmation |
| `executing` | Sub-tasks are running |
| `completed` | All sub-tasks succeeded |
| `failed` | At least one sub-task failed for good. `rnix apply` then fails as well |
| `interrupted` | Cut off by a pause, a kill, or a daemon stop. It can be [continued](#continuing-after-an-interruption) |

A sub-task is `pending`, `executing`, `retrying`, `completed`, or `failed`.

---

## Following the Progress

```bash
rnix intent list                 # All intents, also from before a daemon restart
rnix intent status               # Active intents
rnix intent status intent-1      # One intent in detail
```

```bash
$ rnix intent status intent-1

Intent: intent-1
Root: "Switch the auth module to JWT"
State: executing
Progress: 2/4 (50%)

Nodes:
  [▶ executing] docs         - Update the login documentation  PID: 14
  [▶ executing] test         - Write tests for the JWT login  PID: 13
  [✓ completed] design       - Design the JWT login  PID: 11
  [✓ completed] implement    - Implement the JWT login  PID: 12
...
```

`rnix intent list --json` shortens the results of sub-tasks to 500 characters. `rnix intent status <id> --json` has them in full.

---

## Adding Requirements

```bash
rnix apply "Also support refresh tokens" --update intent-1
```

The LLM merges the new requirement into the existing sub-tasks. Completed sub-tasks that stay the same do not run again. If the change affects a running sub-task, its process is ended before the new version starts. If the update cannot be applied, the intent stays as it was.

---

## Failures and Limits

- A failed sub-task is tried again, up to three attempts in total by default.
- A sub-task that reaches its time, step, or token limit, or whose context is full, fails **without** another attempt, since that would end the same way.
- When a sub-task fails for good, those that depend on it fail, too. Independent ones go on.

```yaml
# ~/.config/rnix/config.yaml
intent:
  timeout: 30m          # per sub-task
  max_steps: 90         # per sub-task
  max_tokens: 1500000   # per sub-task; 0 = no limit
  max_attempts: 3       # attempts in total
  history_max: 200      # finished intents to keep; 0 = all
```

---

## Continuing After an Interruption

Intents are stored on disk. Interruptions do not count as failures and do not use up attempts.

| What happened | How to continue |
|---------------|-----------------|
| You paused the orchestrator | `rnix resume <uuid>`. Unfinished sub-tasks go on where they stopped |
| The daemon was stopped normally | `rnix apply` reconnects by itself. Otherwise use `rnix intent resume <id>` |
| The orchestrator was killed, or the daemon crashed | `rnix intent resume <id>`. Unfinished sub-tasks start over |

Completed sub-tasks never run again. The time limit of a sub-task starts anew when it is continued.

---

## Related Documentation

- [Compose Orchestration](/guide/compose) — Define the workflow yourself
- [AgentShell](/guide/agentshell) — Scripting-based orchestration
- [Autonomous Agents](/guide/autonomous-agents) — Unified reasoning loop
- [Token Economy](/guide/token-economy) — Budget management
