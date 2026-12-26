# Debugging (strace & gdb)

Rnix provides two debugging tools modeled on their Unix namesakes: `strace` shows what a process does, `gdb` lets you stop it and look inside.

---

## strace — Syscall Tracing

Trace every syscall of an agent from any terminal:

```bash
$ rnix strace <pid>
[strace] attached to PID 1
[  0.013s] Open(flags=2, path="/dev/llm/claude") → 3    1ms  ← LLM call
[  5.214s] Write(fd=3, model="sonnet", reasoning_effort="", size=1234) → <nil>    5.20s  ← slow op
[  5.216s] Read(fd=3, length=1048576) → 892    2ms
[  5.217s] Open(flags=0, path="/dev/fs/src/main.go") → 4    1ms
[  5.218s] Read(fd=4, length=1048576) → 2048    1ms
[  5.218s] Close(fd=4) → <nil>    0µs
[strace] detached from PID 1 (process exited)
```

- **Works at any time** — for a running process, events appear as they happen. For a finished one, the recorded events are shown.
- **Annotations** — `← LLM call` marks the opening of an LLM device, `← slow op` marks anything longer than one second.
- **Errors** — failed calls are shown in red with `err(...)` as the result. Without color, the line starts with `[ERR]`.
- **Never slows the agent down** — if the terminal cannot keep up, events are dropped and an `EventsDropped` line gives their number.
- **Output** — arguments are cut at 50 characters; `--verbose` shows them in full, together with the individual fragments of streamed responses. `--json` prints one JSON object per line.
- `Ctrl+C` only ends the tracing. The process keeps running.

---

## Raw LLM I/O {#raw-llm-io}

`strace` shows that an LLM call happened; `--raw` shows exactly what was sent and received. Rnix records the raw request and response of every LLM call:

- **API-based providers** — the HTTP request (URL, headers, body) and response, with parameters such as `reasoning_effort` and `thinking_budget` exactly as sent.
- **CLI-based providers** — the full command (arguments and stdin) plus stdout, stderr, and exit code. A CLI runs the whole session in one call, so there is only one record, at step 1.

```bash
$ rnix strace <pid> --raw            # every captured LLM call
$ rnix strace <pid> --raw --step 3   # a single reasoning step
$ rnix strace <pid> --raw --uuid <uuid>   # select the process by UUID instead
```

- Credentials in headers and command arguments are redacted before anything is written. Prompts and responses are stored as they are.
- Capture is on by default, and each record has a size limit. By default, files not written to for 30 days are deleted, and the oldest ones go first when all of them together exceed 10 GB.
- **Failed calls are recorded too**, with a line `⚠ outcome: error — <error>` above the response. If the fallback model then answers, the step has two records. `--step` shows the last one; without `--step` you see both.
- The same records are available in the dashboard's [Step Inspector](/guide/dashboard#step-inspector) under **Raw I/O**.

See [Configuration › Raw Capture](/guide/configuration#raw-capture) for the `raw_capture` config keys.

---

## Orchestration Exit Codes

The exit code of a process that runs sub-tasks tells you whether something really went wrong:

- A tool error that the agent handled does not make the process fail.
- If a child process or sub-task failed, the parent exits with 1, even if it finished its own work.
- Repeated tool errors stop the process with exit code 1: three times in a row the same error from the same tool, or six errors in total, where each success takes one off the count. Timeouts are tolerated longer, eight in a row. "Not found" and "permission denied" are answers rather than failures and do not count.

`rnix wait` and CI jobs can therefore rely on the exit code.

---

## gdb — Interactive Debugger

Attach to a running agent to set breakpoints, step through its work, and change it while it runs.

### Attach / Detach

```
$ rnix gdb <pid>
[gdb] attaching to PID 1...
[gdb] attached to PID 1 (state=running, intent="Analyze code quality")
[gdb] skills: code-analysis
[gdb] tokens used: 1450
[gdb] type 'help' for commands, 'detach' to disconnect

gdb>
```

The process must be running, and only one gdb session per process is possible. While you are attached, syscalls and reasoning logs scroll by. `detach`, `quit`, or `Ctrl+C` ends the session, removes your breakpoints, and lets the agent run on.

### Breakpoint Types

| Type | Syntax | Stops |
|------|--------|-------|
| **Syscall** | `break syscall Open` | At every syscall with this name |
| **Reasoning** | `break reasoning` | Before each reasoning step |
| **Quality** | `break quality --pattern <regex>` | When a response matches the regular expression |
| | `break quality --eval <text>` | When a response does **not** contain the text |
| **Budget** | `break budget 5000` | Once, when the process has used this many tokens |

The pattern and the text may contain spaces, with or without quotes around them.

```
gdb> break syscall Write
[gdb] breakpoint 1 set
gdb> continue
[gdb] resumed

[gdb] breakpoint hit: syscall breakpoint hit: Write
[gdb] breakpoint ID: 1
```

`info breakpoints` lists the breakpoints, `delete <id>` removes one, and `continue` lets a stopped process run on.

### Step Execution

`step` runs to the next syscall, `step reasoning` to the next reasoning step:

```
gdb> step reasoning
[gdb] stepping reasoning

[gdb] step reasoning (step #5)
```

### State Inspection

`info` shows the PID, state, intent, skills, and tokens. `inspect context` shows what the context contains:

```
gdb> inspect context
[gdb] Context for PID 1 (CtxID: 1):
  System Prompt: 4357 chars (~1245 tokens)
  Messages: 8 total
    system:    0  (~0 tokens)
    user:      3  (~310 tokens)
    assistant: 3  (~670 tokens)
    tool:      2  (~1452 tokens)
  Total estimated tokens: ~3677
  Last Message: [tool] package main ...
```

Open file descriptors and allowed devices are shown in the dashboard's [Detail pane](/guide/dashboard#detail-pane).

### Hot Modification

Change a process without restarting it. The changes apply from the next reasoning step:

| Command | Effect |
|---------|--------|
| `set model <name>` | Use another model of the same provider |
| `set context append <text>` | Add a user message to the conversation |
| `set skills add <name>` | Add the instructions of a skill to the conversation |
| `set env KEY=VALUE` | Add a variable to the environment section of the system prompt |

`record start` and `record stop` control a [recording](/guide/time-travel) from within gdb.

---

## Script-Runner Observability

While `rnix run` executes an [AgentShell](/guide/agentshell) script, Rnix writes an event for each statement to `events.jsonl`, so you can follow the script line by line.

### Event File

Script events are written as NDJSON (newline-delimited JSON) to:

```
~/.local/share/rnix/projects/<project-id>/steps/<process-uuid>/events.jsonl
```

Scripts that run outside a project use `global/` instead of `projects/<project-id>/`.

Each line is a complete JSON object, written as soon as the event occurs.

### Event Types

| Event | Trigger | Purpose |
|-------|---------|---------|
| `ScriptStmtBegin` | At every statement entry | Marks statement start (while, spawn, if, pipeline, export, etc.) |
| `ScriptStmtEnd` | At every statement exit | Marks completion with success/error/stop status |
| `ScriptSpawn` | Before `spawn` execution | Captures agent spawn intent |
| `ScriptWhileIter` | Each while-loop iteration | Tracks iteration count (1-based) |
| `ScriptCondition` | After condition evaluation in `if`/`while` | Records the condition, the value of its left side, and the result (true/false) |
| `ScriptStmtPaused` | When a paused script stops before a statement | Marks where the script waits |
| `ScriptStmtResumed` | When the script runs on | Marks the end of the pause |

### Event Schema

```json
{
  "ts_ms": 1050.5,
  "pid": 12345,
  "syscall": "ScriptWhileIter",
  "args": {
    "line": 12,
    "iteration": 1,
    "condition": "$N != 5"
  },
  "dur_ms": 0
}
```

| Field | Description |
|-------|-------------|
| `ts_ms` | Milliseconds since process start |
| `pid` | Process ID |
| `syscall` | Event type (one of the Script* types above) |
| `args` | Event-specific metadata — always includes `line` (1-based source line) |
| `dur_ms` | Always `0` for script events |

### Dashboard Integration

The Dashboard Timeline pane renders script events in real-time with formatted summaries:

```
L12 ▸ while                          (statement begin)
L12 ↻ while iter=1 ($N != 5)        (loop iteration)
L12 ? $N != 5 → T                   (condition evaluated true)
L47 ↳ spawn "build hello" → $r      (agent spawn)
L47 ✓ spawn                         (statement completed)
```

Three or more consecutive events for the same kind of statement are folded into a group to keep the timeline readable.

### Viewing Events

Events can be consumed through:

1. **Dashboard** — the Timeline pane, live or afterwards
2. **strace** — `rnix strace <pid>`
3. **IPC** — the `list_events` method returns the events of a process by PID or UUID
4. **Direct file access** — read `events.jsonl`. For finished processes it may be compressed as `events.jsonl.zst`

---

## Related Documentation

- [Time-Travel Debugging](/guide/time-travel) — Record, replay, and fork-continue
- [Distributed Tracing](/guide/distributed-tracing) — Cross-process causal tracing
- [Visual Dashboard](/guide/dashboard) — Multi-pane TUI debugging
- [Regression Testing](/guide/testing) — Automated behavior testing
- [Reference Manual](/reference/) — Complete syscall and CLI command details
