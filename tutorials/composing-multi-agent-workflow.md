# Tutorial 3: Composing Multi-Agent Workflows

This tutorial walks you through using Rnix Compose to orchestrate multiple agents collaborating on a complex task, and monitoring execution in real-time with `rnix top`.

---

## Prerequisites

- Completed [Tutorial 1: Writing Your First Skill](/tutorials/writing-first-skill) (familiar with Skill and Agent creation)
- Working in the `rnix-tutorial/` project from Tutorial 1 (with DeepSeek provider configured). Any process data left from earlier tutorials does not affect this tutorial
- Basic understanding of Rnix process and VFS concepts (see [Core Concepts](/guide/concepts))

---

## What You Will Learn

1. How to design multi-agent DAG workflows
2. How to write `compose.yaml` to define agent dependencies
3. How to launch workflows with `rnix compose up`
4. How to monitor execution in real-time with `rnix top`
5. How to use pipe syntax and AgentShell scripts for more flexible orchestration

---

## Step 1: Design the Multi-Agent Workflow

### Scenario

We will build a code review workflow with three stages:

1. **Analyzer** — reads code files and outputs a code quality analysis
2. **Doc Generator (doc-gen)** — writes improvement suggestions based on the analysis
3. **Checker** — verifies the quality of the suggestions

### DAG Dependencies

```
analyzer ──→ doc-gen ──→ checker
```

`doc-gen` depends on `analyzer` completing first, and `checker` depends on `doc-gen` completing first. This is a simple linear DAG.

Compose starts each agent as soon as the agents it depends on are done. Agents that do not depend on each other run at the same time: if both A and B depend on C, they start together when C is done.

### Preparing Agents

This tutorial uses the built-in `code-analyst` agent and the default agent, so there is nothing to create.

---

## Step 2: Write compose.yaml

Create `compose.yaml` in the project's `.rnix/` directory (i.e. `.rnix/compose.yaml`, the default path `rnix compose up` looks for):

```yaml
version: "1.0"
intent: "Code review workflow"
model: "deepseek-flash"
agents:
  analyzer:
    intent: "Analyze code quality of src/server.go"
    agent: "code-analyst"
  doc-gen:
    intent: "Write improvement suggestions based on the analysis results"
    depends_on:
      analyzer: completed
  checker:
    intent: "Verify the quality and completeness of the recommendations"
    depends_on:
      doc-gen: completed
```

### Field Reference

| Field | Description |
|-------|-------------|
| `version` | Always `"1.0"` |
| `intent` | Overall workflow description |
| `model` | Default model for all agents (individual agents can override it) |
| `agents` | Map of node name to node |
| `agents.<name>.intent` | Task description for this agent |
| `agents.<name>.agent` | Agent definition to use. Without it, an agent with the name of the node is used if there is one, otherwise the default agent |
| `agents.<name>.depends_on` | Dependencies: `<upstream node>: completed` |

A misspelled field is an error. See [Compose Orchestration](/guide/compose#file-reference) for all fields.

### How the DAG Scheduling Engine Works

1. **Parses the dependency graph** — a cycle or an unknown node in `depends_on` is an error
2. **Starts agents as they become ready** — first those without dependencies, then each one whose dependencies have completed
3. **Passes results on** — an agent gets the output of its **direct** dependencies in its system prompt. Here `checker` sees the output of `doc-gen`, but not that of `analyzer`; to pass it on as well, add `analyzer: completed` to its `depends_on`
4. **Skips after failures** — if an agent fails, the agents that depend on it are skipped

---

## Step 3: Run rnix compose up

```bash
rnix compose up
```

The first line appears at once, the rest when all agents are done:

```
[compose] Starting orchestration: "Code review workflow"
[compose] [1/3] analyzer: done (0)
[compose] [2/3] doc-gen: done (0)
[compose] [3/3] checker: done (0)
[compose] Orchestration complete

  Agent            Status     Exit   Tokens   Duration
  ──────────────── ────────── ────── ──────── ────────
  analyzer         done       0      1.4k     3.8s
  doc-gen          done       0      1.2k     4.2s
  checker          done       0      890      2.5s

  Total: 3 agents | 3 succeeded | 0 failed | 0 skipped
  Tokens: 3.5k | Duration: 10.5s

[checker]
The suggestions are complete and correct. ...
```

At the end you see the output of the agents that no other agent depends on, here `checker`.

---

## Step 4: Real-Time Monitoring with rnix top

While the workflow is running, open another terminal and run:

```bash
rnix top
```

You will see a list of the running processes:

```
rnix top — 1 active | Tokens: 1,200 | Up: 2.3s

  PID   PPID  STATE     AGENT                 TOKENS  ELAPSED
  ──────────────────────────────────────────────────────────────
▸ 5     0     running   code-analysis          1,200     2.3s

  [Enter: dashboard | K: kill | q: quit | ↑↓/jk: navigate]
```

The list is refreshed twice a second. Things to know when reading it:
- The `AGENT` column shows the skills of the process
- Only agents that have started are listed. `doc-gen` and `checker` appear when it is their turn
- `Up` is the time since you opened `rnix top`

Press `q` to exit `rnix top`.

---

## Step 5: View Results

### View Compose Output

To get the output of every agent, use JSON output. This runs the workflow again:

```bash
rnix compose up --json
```

The command prints one line; formatted, it looks like this:

```json
{
  "ok": true,
  "data": {
    "agents": [
      {"name": "analyzer", "status": "done", "exit_code": 0, "tokens_used": 1450, "elapsed_ms": 3800, "output": "..."},
      {"name": "doc-gen", "status": "done", "exit_code": 0, "tokens_used": 1180, "elapsed_ms": 4200, "output": "..."},
      {"name": "checker", "status": "done", "exit_code": 0, "tokens_used": 890, "elapsed_ms": 2500, "output": "..."}
    ],
    "summary": {
      "total": 3,
      "succeeded": 3,
      "failed": 0,
      "skipped": 0,
      "total_tokens": 3520,
      "total_elapsed_ms": 10500
    }
  }
}
```

### View Reasoning Logs

To follow the reasoning of an agent while it runs, take its PID from `rnix top` or `rnix ps`:

```bash
rnix log 5
```

For a finished agent, use `rnix strace 5`, which also shows recorded events. `rnix ps -a` lists finished processes.

---

## Step 6: Cleanup

Finished agents need no cleanup. To stop a workflow that is still running, press Ctrl+C in its terminal, or run this in another one:

```bash
rnix compose down
```

This stops the processes that were started from the same compose file, suspended ones included.

---

## Advanced Scenarios

### Pipe Syntax Alternative

For simple linear workflows, you can use pipe syntax instead of a compose file:

```bash
rnix -i 'spawn "Analyze src/server.go" --agent=code-analyst | spawn "Write improvement suggestions" | spawn "Check the suggestions"'
```

The pipe operator `|` puts the previous agent's result in front of the next agent's intent, as a `[PIPE_INPUT]` block. Only the last result is shown.

### Using Variables

Scripts can use variables, for example to change the target in one place:

```bash
rnix -i '
export TARGET=./src/server.go
spawn "Analyze the code quality of $TARGET" --agent=code-analyst | spawn "Write improvement suggestions"
'
```

Compose files do not have variables; write the value into the `intent`.

### Using if/else Conditional Branching

Longer scripts are easier to keep in a file. Save this as `review.ash`:

```bash
review = spawn "Review src/server.go. Answer PASS or FAIL in the last line" --agent=code-analyst --result-last-line
if $review == PASS
  spawn "Write a short approval note for src/server.go"
else
  spawn "Write a plan to fix the problems in src/server.go" on-error spawn "Explain why the plan could not be written"
end
```

Run it with:

```bash
rnix run review.ash
```

- **`if/else/end`** — branches on a result
- **`--result-last-line`** — keeps only the last line of the answer, so it can be compared
- **Variable assignment** — `review = spawn "..."` keeps the result; `$review.exitcode` is the exit code
- **`on-error`** — runs another agent if this one fails

See [AgentShell](/guide/agentshell) for loops, functions, and parallel execution.

---

## Next Steps

- [Tutorial 4: Observing Intelligence Emergence](/tutorials/observing-emergence) — watch stem cell differentiation, reputation, and synergy in action
- [Compose Orchestration](/guide/compose) — token budgets, tool limits, SLA, and resuming failed nodes

## Related Documentation

- [Core Concepts](/guide/concepts) — mental model for processes, VFS, and Skills
- [CLI Reference](/reference/cli) — all parameters of compose, top, and log
