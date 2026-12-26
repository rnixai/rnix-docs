# Autonomous Agents (Unified Reasoning + Stem Cell)

Rnix supports autonomous agent reasoning through the unified reasoning loop and stem cell differentiation — agents that autonomously decide their actions each step, and automatically specialize based on task requirements.

---

## Unified Reasoning Loop

Every Rnix agent runs a single `reasonStep` loop. Each step, the LLM autonomously selects one of these actions:

```
┌─────────────────────────────────────────┐
│           reasonStep Loop               │
│                                         │
│   LLM ──→ ActionType ──→ Execute        │
│    ▲                        │           │
│    └────── context ◄────────┘           │
│                                         │
└─────────────────────────────────────────┘
```

| Action | Tool | Description |
|--------|------|-------------|
| `tool_call` | `Read`, `Bash`, … | Run one or more tools |
| `plan` | `EnterPlanMode` | Write down an execution plan before acting |
| `replan` | `Replan` | Revise the current plan |
| `spawn` | `Agent` | Start a child process and wait for its result |
| `specialize` | `Skill` | Load another skill |
| `discover_skill` | `ToolSearch` | Search for deferred skills |
| `complete` | `Complete` | Output the final result and exit (code 0) |
| `text` | — | An answer without a tool call: the final answer |

### Planning Configuration

Planning is a configurable capability, not a separate mode:

```yaml
name: my-analyst
description: "Self-directed code analysis agent"
planning: true              # default: true — LLM can choose to plan
models:
  preferred: deepseek-flash
skills:
  - code-analysis
```

- `planning: true` (default) — the LLM has the planning tools and can plan before executing
- `planning: false` — no planning tools and no planning guidance in the prompt

### Built-in Safety Mechanisms

- **Errors go back to the LLM**: a failed tool call is written into the context, so the LLM can see it and change its approach
- **Circuit breaker**: the process ends with exit code 1 after 3 identical tool errors in a row (same tool path and error code), or when errors keep accumulating with few successes in between
- **Errors that do not count**: failures of `Skill`, planning and replanning, and "not found" and "permission denied" answers from devices — an agent that handles a 404 by trying another URL is not penalized
- **Loop detection**: a loop requires **repeated identical results**, not just repeated use of the same tool. Two tracks run in parallel — fine-grained (action, tool, input, result; default threshold 30) and coarse (action, tool, result, ignoring input; default 60). Reaching the threshold emits a `LoopDetected` event; reaching 2× suspends the process with `loop_detected`. Warnings are not injected into the conversation. Thresholds are set per agent with `loop_threshold` / `coarse_loop_threshold`; a negative value disables a track. Results that contain timestamps or random IDs never repeat, so step, token, cost and step-timeout limits remain the backstop

### Mission Command

Agents can spawn child agents using **mission command** — specifying intent without dictating execution details:

```
Parent → Spawn "Analyze authentication module"
           → Child decides HOW to analyze
           → Child may spawn its own children
           → Results flow back to parent context
```

Child agents run their own reasonStep loops, making independent decisions about execution strategy. The parent waits for the result. A child inherits the provider and the permission limits of its parent, and spawning can go at most 4 levels deep.

---

## Stem Cell Differentiation

When you start a process without `--agent`, Rnix uses the agent `stem`: a general agent without skills of its own that picks matching skills for each task.

### How It Works

```
stem (no skills)
         │
         │  Receives intent: "Analyze security vulnerabilities"
         ▼
    Match against the installed skills
         │  → code-analysis (1.00)
         │  → security-scan (0.67)      ← a skill of your own
         ▼
    Differentiated agent
    Skills: [code-analysis, security-scan]
```

1. **Matching** compares the words of the intent with the `name` and `description` of every installed skill. The score is the share of the intent's words that the skill contains; below 0.34 the skill is not used. Words must match, so an intent in Chinese does not find a skill described only in English
2. **Ranking** — when several skills match, their order also depends on how often each one succeeded when it was the only skill loaded. In 10% of the cases this step is skipped so that other skills get a chance too
3. **Loading** — at most 3 skills with 40 KB of text in total are loaded. They add instructions but do not restrict the agent's tools
4. **Progressive specialization** — while running, the agent can load more skills with the `Skill` tool. If the process had no tool limits until then, it is limited to the tools that skill declares; a process with limits never gets more tools this way
5. **Differentiation memory (DiffMemory)** remembers which skills were used for an intent. The same words in the same project get the same skills again without matching, unless the number of installed skills has changed. It is stored in `~/.local/share/rnix/diffmemory/diffmemory.json` and survives a daemon restart

The CLI shows the result when the process starts:

```
[stem]   intent match: code-analysis (1.00), security-scan (0.67)
[stem]   selected: [code-analysis, security-scan]
```

If nothing matches, these lines are missing and the agent works without skills.

### Differentiation Lineage

The lineage shows which skills a process loaded, when and why. It is for observation only and does not influence later decisions:

```bash
$ rnix lineage 5
Lineage for PID 5

[1] 2026-12-26 10:00:00  initial differentiation
    Skills: code-analysis, security-scan
    Trigger: "Analyze security vulnerabilities"
    Source: keyword-match
```

`Source` is `keyword-match`, `memory-reuse` (from DiffMemory) or `specialize` (loaded while running). The lineage is kept in memory: query it while the process runs or within about a minute after it ended.

### Feedback Loop

Results of earlier runs influence which skills are preferred later:

```
Intent → match skills by keyword
           → re-rank by each skill's own success rate
              → run with the selected skills
                 → record the result: skills used, success, tokens
                    → the next ranking uses it
```

The success rates of skill **combinations** and the [reputation](/guide/token-economy) of agents are recorded as well. They are shown by `rnix synergy list` and `rnix reputation`, but do not change which skills are picked.

---

## Intent-Driven Decomposition

The Intent System (see [Intent System](/guide/intent-system)) works naturally with autonomous agents — it decomposes high-level intents into sub-task DAGs, and each node can be executed by an agent that autonomously decides its approach through the unified reasoning loop.

```
User Intent: "Refactor authentication to use JWT"
    │
    ├── [Decomposed into sub-tasks]
    │
    ├── analyze → autonomously decides what to examine
    ├── design  → plans architecture approach, spawns sub-agents if needed
    ├── implement → executes tools, spawns sub-agents as needed
    └── test    → decides test strategy, runs verification
```

---

## Related Documentation

- [Intelligence Emergence](/guide/emergence) — How differentiation, reputation, and synergy produce emergent intelligence
- [Intent System](/guide/intent-system) — Declarative intent decomposition and reconciliation
- [Token Economy](/guide/token-economy) — Budget pools, reputation, and synergy feedback
- [Security & Self-Healing](/guide/security) — Immune system and capability migration
- [Agents & Skills](/guide/agents-and-skills) — Agent and Skill definitions
- [Compose Orchestration](/guide/compose) — Static multi-agent DAG workflows
