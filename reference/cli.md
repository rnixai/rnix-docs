## 4. CLI Command Reference

### 4.1 Global Flags

| Flag | Short | Type | Description |
|------|--------|------|------|
| `--json` | — | `bool` | JSON format output |
| `--verbose` | `-v` | `bool` | Verbose output |
| `--quiet` | `-q` | `bool` | Quiet output |
| `--model` | `-m` | `string` | LLM model to use (e.g. `sonnet`/`opus`/`haiku`) |
| `--provider` | — | `string` | LLM provider override (see `providers.yaml`) |
| `--fallback-model` | — | `string` | Override agent fallback model (empty = use agent manifest) |
| `--fallback-provider` | — | `string` | Override agent fallback provider (empty = same as primary) |
| `--reasoning-effort` | — | `string` | Reasoning effort passed through to the provider (e.g. `low`/`medium`/`high`); empty uses the provider default. See [LLM Providers › Reasoning Effort](/guide/llm-providers#reasoning-effort) |

**Output Mode Priority:** `--json` > `--quiet` > `--verbose` > default

These flags are accepted by all subcommands. `rnix daemon`, `rnix config show` and `rnix heartbeat status` always print text, even with `--json`. With `--quiet`, `rnix -i` prints nothing; check its exit code.

`rnix --version` prints the version, and `rnix completion <bash|zsh|fish|powershell>` prints a shell completion script.

**Exit codes of the `rnix` command:**

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | The command failed. `rnix -i` also returns `1` when the process was suspended |
| `2` | Wrong arguments, an unknown flag or command, or an error before the work could start |
| `130` | A second `Ctrl+C` ended the command, or a script was interrupted |

[`wait`](#rnix-wait), `compose` and [`doctor`](#rnix-doctor) have further codes, listed in their sections.

### 4.2 rnix -i \<intent\> — Root Command

```
Usage: rnix -i <intent> [flags]
```

The daemon is started automatically if it is not running. The intent is passed via the `-i`/`--intent` flag, **not** as a positional argument — the root command rejects positional arguments. Without `-i`, `rnix` prints help.

**Private Flags:**

| Flag | Short | Type | Default | Description |
|------|--------|------|--------|------|
| `--intent` | `-i` | `string` | `""` | Intent string to spawn an agent |
| `--max-steps` | — | `int` | `0` | Maximum reasoning steps (`0` = no limit) |
| `--agent` | — | `string` | `""` | Agent definition name |
| `--tools` | — | `string` | — | Comma-separated names of the only tools the agent may use, e.g. `Read,Grep`. CLI providers ignore it |
| `--dashboard` | — | `bool` | `false` | Open dashboard after spawning the agent |
| `--parent` | — | `uint` | `0` | Attach the spawned process under this parent PID (defaults to `$RNIX_PARENT_PID` when set). |

The global `--model`/`--provider`/`--reasoning-effort` flags (see section 4.1) also apply to the root command.

**`--parent` / `RNIX_PARENT_PID` — Attach an externally spawned process to the tree.** By default a process spawned from outside a running Rnix process becomes a root of the process tree. Passing `--parent <pid>` (or exporting `RNIX_PARENT_PID=<pid>` for tools that shell out to `rnix`) attaches it under the given parent PID instead, so the Dashboard shows accurate parent/child relationships and spawn-depth limits still apply. The flag takes precedence over the environment variable.

**Default Output Example:**

```
[kernel] spawning PID 1 (uuid: …0a1b2c, deepseek/deepseek-flash)...
[agent/1] step 1: /dev/fs → # Rnix  An operating system for AI agents...
[agent/1] step 2: Analysis result content...
══ Result ══════════════════════════════════════════════════════════════════════
  Analysis result content...
════════════════════════════════════════════════════════════════════════════════
[kernel] PID 1 exited(0) | deepseek/deepseek-flash | tokens: 1234 | elapsed: 6.2s
```

Each completed step prints one line. `--verbose` also announces every step as it starts (`reasoning step 1...`). Results longer than 20 lines are shortened on screen; use `--json` for the full text.

`Ctrl+C` sends SIGTERM to the process and waits for it to end. A second `Ctrl+C` leaves at once with exit code `130`.

**Examples:**

```bash
rnix -i "analyze ./README.md"
rnix -i "refactor error handling in main.go"
rnix -i "analyze project structure" --json
rnix -i "review the README" --tools Read,Grep
```

**JSON Success Response:**

```json
{"ok": true, "data": {"pid": 1, "result": "...", "tokens_used": 1234, "elapsed_ms": 6200, "exit_code": 0}}
```

**JSON Error Response:**

```json
{"ok": false, "error": {"code": "ERROR", "message": "...", "device": "/dev/llm"}}
```

If the process was suspended, the code is `SUSPENDED` and the `pid` and `uuid` are included, so you can continue with `rnix resume <uuid>`:

```json
{"ok": false, "error": {"code": "SUSPENDED", "message": "...", "device": "/dev/llm", "pid": 1, "uuid": "..."}}
```

With `--json`, one JSON object per completed step is printed first, one per line. The response above is always the last line.

### rnix daemon — Daemon Management {#rnix-daemon}

```
Usage: rnix daemon [command]
Subcommands:
  start     Start the daemon if it is not already running
  status    Show daemon status (running state, version, socket path, process count, providers)
  stop      Stop the running daemon
```

**`rnix daemon status` Output Example:**

```
status:  running
version: 0.20.0
commit:  cd9c568
built:   2026-12-26T07:23:57Z
socket:  /run/user/1000/rnix/rnix.sock
procs:   1 active / 3 total
```

Below that, the `providers:` list shows the health and driver of each LLM provider. When the daemon is not running, only `status: stopped` and the socket path are printed.

**`rnix daemon start`** prints `daemon started`, or `daemon is already running`, followed by the status.

**`rnix daemon stop`** prints `daemon stopped`, or `daemon is not running`. Running processes are suspended and saved first, which can take up to a minute; they continue when the daemon starts again.

The daemon exits by itself after 60 seconds without connections, unfinished processes (running or suspended) or scheduled jobs.

### 4.3 rnix ps — Process List

```
Usage: rnix ps [flags]
Arguments: None
```

**Flags:**

| Flag | Description |
|------|-------------|
| `-a`, `--all` | Show all processes including completed/dead (active + historical) |
| `-v`, `--verbose` | Show extra columns (PPID, exit reason, intent) |
| `-q`, `--quiet` | Print one PID per line |
| `--json` | Output structured JSON |
| `--uuid` | Show UUID column (auto-enabled with `-a`) |

**Default Mode — Table Format:**

```
  PID   STATE       SKILL                     TOKENS   ACTIVE           ELAPSED
─────   ─────────   ───────────────   ──────────────   ─────────────   ────────
    1   running     code-analysis              1,456   1s/4                3.2s

1 active, 1 total
```

- **TOKENS** shows `used/limit` when the process has a token budget. A **COST** column appears when any process has a cost limit.
- **ACTIVE** shows the time since the last sign of activity and the number of tool calls so far (`1s/4`). Suspended processes show `— (susp)`.
- Narrow terminals (under 80 columns) hide some columns; wide ones (120 or more) also show the intent.

**--all — Include Historical Processes:**

```
$ rnix ps -a
  PID   UUID      STATE       SKILL                     TOKENS   ACTIVE           ELAPSED
─────   ───────   ─────────   ───────────────   ──────────────   ─────────────   ────────
    1   …0a1b2c   running     code-analysis              1,456   1s/4                3.2s
    2   …0d3e4f   dead        —                        12,300   —                   8.5s

1 active, 1 dead, 2 total
```

The UUID column shows the last 6 characters. Use `--json` to get the full UUID, for example for `rnix resume`. `rnix ps` does not start the daemon. While it is stopped, `-a` reads the history from disk.

**--verbose — With Extra Fields:** adds the PPID, EXIT (exit reason) and INTENT columns.

**--quiet — One PID Per Line:**

```
1
2
```

**--json — Structured JSON:**

```json
{
  "ok": true,
  "data": {
    "processes": [
      {
        "pid": 1,
        "uuid": "019746a0-1234-7000-8000-0000000a1b2c",
        "ppid": 0,
        "state": "running",
        "intent": "Analyze code",
        "skills": ["code-analysis"],
        "tokens_used": 456,
        "elapsed_ms": 3200,
        "provider": "deepseek",
        "model": "deepseek-flash"
      }
    ]
  }
}
```

Dead and suspended processes additionally carry `suspend_reason` (e.g. `quota_exhausted`, `loop_detected`, `context_full`), `exit_reason`, and `exit_code` (with `exit_code_set: true`), so you can see why a process ended — including asynchronous driver failures such as an exhausted rate limit.

**When No Active Processes:** `No active processes.`

### 4.4 rnix kill \<pid\> — Process Termination

```
Usage: rnix kill <pid>
Arguments: <pid> — Process ID (decimal number, exactly 1 argument)
Signal: Always sends SIGTERM(1)
```

The process's child processes are stopped too. A suspended process can also be killed.

**Success Output:**

```
[kernel] PID 1: signal sent (SIGTERM)
```

### rnix wait \<pid\> — Block Until Process Exit {#rnix-wait}

Block until the target process reaches a terminal state (`Zombie` / `Dead`), then propagate its exit code as this command's own exit code. This enables spawn-then-poll orchestration over the shell channel without parsing `rnix ps` output. Already-finished processes (including reaped ones found in history) return immediately.

```
Usage: rnix wait <pid> [--timeout <duration>] [--json]
Arguments: <pid> — Process ID (a positive integer, exactly 1 argument)
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--timeout` | `string` | `""` | Bound the wait (Go duration, e.g. `30s`, `2m`). On expiry the command exits `124` (GNU `timeout` convention) and the target process is left untouched, so the same PID can be waited again to keep polling. Must be positive; omit to wait forever. |
| `--json` | `bool` | `false` | Emit structured JSON (`pid` / `exit_code` / `exit_reason` / `timed_out`). |

**Exit codes:** the target's exit code (terminal state) / `124` (timeout) / `1` (bad arguments, NOT_FOUND, or daemon down).

`wait` does **not** auto-start the daemon: a freshly started daemon has no process to wait for, so a daemon-down state is a hard failure. A suspended process does not complete a wait (Unix `wait(2)` semantics: the wait blocks across suspend/resume); use `--timeout` to bound that case.

**Success Output:**

```
PID 1 exited with code 0 (completed)
```

**JSON Output:**

```json
{"ok": true, "data": {"pid": 1, "exit_code": 0, "exit_reason": "completed", "timed_out": false}}
```

**Examples:**

```bash
rnix wait 1                  # block until PID 1 exits, propagate its code
rnix wait 1 --timeout 30s    # give up after 30s (exit 124), leave PID 1 running
rnix wait 1 --json           # machine-readable result
```

### 4.5 rnix strace \<pid\> — Syscall Tracing

```
Usage: rnix strace <pid>
Arguments: <pid> — Process ID (exactly 1 argument)
```

For a process that has already finished, the recorded events are printed instead.

**Three Output Modes:**

**Default Mode — Formatted Trace Lines:**

```
[strace] attached to PID 1
[  0.013s] Open(flags=2, path="/dev/llm/deepseek") → 3    1ms  ← LLM call
[  5.214s] Write(fd=3, model="deepseek-flash", reasoning_effort="", size=1234) → <nil>    5.20s  ← slow op
[  5.216s] Read(fd=3, length=1048576) → 892    2ms
[  5.217s] Open(flags=0, path="/dev/fs/README.md") → 4    0µs
[  5.218s] Read(fd=4, length=1048576) → 2048    1ms
[  5.218s] Close(fd=4) → <nil>    0µs
[strace] detached from PID 1 (process exited)
```

**Annotation Markers:**

- `← LLM call` — operations whose arguments name a `/dev/llm/` device
- `← slow op` — operations taking more than 1 second

**--verbose — Full Parameters and Results**

**--json — Per-line JSON (SyscallEventWire Structure):**

```json
{"timestamp_ms": 13, "pid": 1, "syscall": "Open", "args": {"flags": 2, "path": "/dev/llm/deepseek"}, "result": 3, "duration_ms": 1.0}
```

**--raw — Raw LLM Request/Response Capture:**

Replays the raw request and response recorded for each LLM call of the process — the HTTP request/response for API-based providers, or the full command invocation and output for CLI-based providers. Useful for verifying exactly what was sent to a model (prompt, parameters, reasoning effort). Add a step number to inspect a single call. Credentials are redacted in the capture.

```bash
rnix strace <pid> --raw                  # all captured LLM calls
rnix strace <pid> --raw --step 3         # a single reasoning step
rnix strace <pid> --raw --uuid <uuid>    # locate an already-reaped process
```

The `--uuid <uuid>` flag overrides PID resolution with an explicit process UUID, letting `--raw` locate processes that have already been reaped (PID no longer in the table).

Works for both live and already-finished processes (captures are persisted with the process history). See [Debugging › Raw LLM I/O](/guide/debugging#raw-llm-io).

**SIGINT Behavior:** Only detaches the trace; does not affect the traced process.

### 4.6 rnix version — Version Information

```
Usage: rnix version
```

**Default Output:**

```
rnix v0.20.0
commit:  cd9c568
built:   2026-12-26T07:23:57Z
```

`dirty` is true, and the commit ends in `+dirty`, when the binary was built from modified sources. A build without version information reports `v0.0.0`.

**JSON Output:**

```json
{"ok": true, "data": {"version": "0.20.0", "git_commit": "cd9c568", "build_date": "2026-12-26T07:23:57Z", "dirty": false}}
```

### 4.7 JSON Response Format

Commands with `--json` output use this `JSONResponse` wrapper. Exceptions: `doctor`, `intent status`, `intent list` and `apply --update` print their data without it, and streaming commands such as `strace` and `log` print one JSON object per line.

```go
type JSONResponse struct {
    OK    bool `json:"ok"`
    Data  any  `json:"data,omitempty"`
    Error any  `json:"error,omitempty"`
}
```

**On Success:** `ok=true`, `data` contains command-specific data

**On Failure:** `ok=false`, `error` contains `message` and, depending on the command, some of these fields:

```go
type jsonErrorData struct {
    Code    string `json:"code"`
    Message string `json:"message"`
    Syscall string `json:"syscall,omitempty"`
    Device  string `json:"device,omitempty"`
    PID     uint64 `json:"pid,omitempty"`  // suspended process
    UUID    string `json:"uuid,omitempty"` // suspended process
}
```

### 4.8 rnix init — Initialize Configuration

Initialize global configuration (`~/.config/rnix/`) and project configuration (`.rnix/`) directories.

```
Usage: rnix init
Arguments: None
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--with-mcp-examples` | `bool` | `false` | Generate `~/.config/rnix/mcp.yaml` containing a Playwright MCP example server |

**Behavior:**

1. **Global init** — Creates `~/.config/rnix/` with subdirectories `agents/`, `skills/`, extracts embedded agents and skills, generates default `providers.yaml`, `config.yaml` and `init.yaml`
2. **Project init** — Creates `.rnix/` in the current working directory with subdirectories `agents/`, `skills/`, `data/`, `state/`, and a stub `config.yaml`

If the directories already exist, the corresponding step is skipped with a message.

**Example:**

```
$ rnix init
initialized global config: /home/user/.config/rnix
initialized project config: /path/to/project/.rnix
```

### 4.9 rnix top — Real-time Process Monitor

Interactive TUI showing process tree, status, and resource consumption in real-time.

```
Usage: rnix top
Arguments: None
```

**Display:** Full-screen alternate-screen TUI with a summary bar (active count, total tokens, uptime) and a process table showing PID, PPID, STATE, AGENT, TOKENS, and ELAPSED columns. Processes are displayed as a tree hierarchy based on parent-child relationships.

**Keybindings:**

| Key | Action |
|-----|--------|
| `q` / `Ctrl+C` | Quit |
| `j` / `Down` | Move cursor down |
| `k` / `Up` | Move cursor up |
| `Enter` | Open the selected process in the dashboard |
| `K` | Kill selected process (SIGTERM) |

**Refresh Rate:** 500ms polling interval. The daemon must be running.

### 4.10 rnix log \<pid\> — Reasoning Log Viewer

Stream reasoning logs from a running agent, categorized as `[think]`, `[tool]`, and `[output]`.

```
Usage: rnix log <pid>
Arguments: <pid> — Process ID (exactly 1 argument)
```

**Flags:**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--filter` | `string` | `""` | Filter by log category (`think`, `tool`, `output`) |

**Example:**

```
$ rnix log 5
[rnix log] attached to PID 5

[  0.123] [think]  Analyzing the project structure...
[  1.456] [tool]   /dev/fs → # Rnix
[  3.789] [output] The project has 3 modules...
```

Press `Ctrl+C` to detach without affecting the traced process.

### 4.11 rnix gdb \<pid\> — Interactive Debugger

Attach to a running agent process and enter an interactive debugging session. Receives both syscall events and reasoning logs in real-time.

```
Usage: rnix gdb <pid>
Arguments: <pid> — Process ID (exactly 1 argument)
```

**Interactive Commands:**

| Command | Description |
|---------|-------------|
| `break syscall <name>` | Break on a specific syscall |
| `break reasoning` | Break before each reasoning step |
| `break quality --pattern <pat>` | Break when LLM output matches a regular expression |
| `break quality --eval <text>` | Break when LLM output does not contain the text |
| `break budget <tokens>` | Break when token usage reaches threshold |
| `delete <bp_id>` | Delete breakpoint by ID |
| `info breakpoints` | List all breakpoints (`info` alone shows the process) |
| `continue` / `c` | Resume execution after breakpoint |
| `step [syscall\|reasoning]` | Run to the next syscall (default) or reasoning step |
| `inspect context` | Show context info with token estimates |
| `set model <name>` | Override LLM model |
| `set context append <text>` | Append text to context |
| `set skills add <name>` | Add a skill to the agent |
| `set env KEY=VALUE` | Set an environment variable for the process |
| `record start` / `record stop` | Start/stop recording within session |
| `detach` / `quit` / `q` | Disconnect from debug session |
| `help` / `h` | Show the command list |

**Example:**

```
$ rnix gdb 1
[gdb] attaching to PID 1...
[gdb] attached to PID 1 (state=running, intent="Analyze code")
[gdb] tokens used: 456
[gdb] type 'help' for commands, 'detach' to disconnect

gdb> break syscall Write
[gdb] breakpoint 1 set
gdb>
[gdb] breakpoint hit: syscall breakpoint hit: Write
[gdb] breakpoint ID: 1
gdb> continue
[gdb] resumed
gdb> detach

[gdb] detached from PID 1
```

### 4.12 rnix dashboard — Visual Debugging Dashboard

Interactive TUI dashboard showing agent tree, timeline, and more in a multi-pane layout.

```
Usage: rnix dashboard [flags]
Arguments: None
```

| Flag | Type | Description |
|------|------|-------------|
| `--pid <pid>` | `uint` | Select this process at startup |
| `--load <path\|record-id>` | `string` | Open a recording for offline replay |
| `--follow` | `bool` | Always select the most active process (toggle with `A`); cannot be combined with `--load` or `--pid` |

**Panes** (switch with the number keys):

- `1` **Tree** — process tree with status and token usage
- `2` **Timeline** — events and reasoning steps of the selected process
- `3` **Heatmap** — how the context budget is used
- `4` **Detail** · `5` **Intent** · `6` **Security** · `7` **Trace** · `8` **Eval**

**Main keys:** `Tab` cycles the pane focus, `z` expands the current pane, `p` pauses the selected process tree, `r` resumes a process, `f` forks an ended process (Tree pane), `L` opens the step inspector, `?` lists all keys and `q` quits. See [Dashboard](/guide/dashboard).

### 4.13 rnix record — Execution Recording

Record execution events (syscalls, LLM responses, context changes, state transitions) for offline analysis and time-travel debugging. `start` and `stop` need a running daemon; `list` does not.

```
Usage: rnix record <start|stop|list> [pid]
Subcommands:
  start <pid>   Start recording events for the given process
  stop <pid>    Stop recording and persist to disk
  list          List all recorded sessions, and processes with recorded steps
```

**Examples:**

```
$ rnix record start 1
Recording started for PID 1 (record-id: 1-1709856000)

$ rnix record stop 1
Recording stopped for PID 1 (42 events captured)

$ rnix record list
RECORD-ID            PID    STATUS       EVENTS   START                INTENT
1-1709856000         1      completed    42       2026-03-15 10:00:00  Analyze code
```

### 4.14 rnix replay \<record-id|uuid\> — Replay Recorded Trace

Load a recorded execution trace and enter an interactive replay session. Reads local files and does not require a running daemon. Instead of a record ID you can pass a process UUID, or a unique prefix of one, to walk through the reasoning steps that Rnix records for every process.

```
Usage: rnix replay <record-id|uuid>
Arguments: <record-id|uuid> — Recording identifier or process UUID (exactly 1 argument)
```

**Interactive Commands:**

| Command | Description |
|---------|-------------|
| `next` / `n` | Forward one event |
| `prev` / `p` | Backward one event |
| `goto <seq_num>` | Jump to event by sequence number |
| `list` / `l` | Show events around current position |
| `diff <seq1> <seq2>` | Compare context at two time points (recordings only) |
| `fork` | Fork from the current position: `append`, `show`, `continue`, `cancel`. `continue` needs a running daemon |
| `info` / `i` | Show recording summary |
| `quit` / `q` | Exit replay |

**Example:**

```
$ rnix replay 42-1709856000
[replay] Loading record 42-1709856000...
[replay] PID: 42 | Intent: "Analyze code" | Events: 15 | Status: completed
[replay] Duration: 12s
[replay] Type 'help' for commands, 'quit' to exit

replay> next
```

### 4.15 rnix trace — Distributed Trace Viewer

View distributed trace data. Every top-level process creates a trace that its child processes share; a compose run shares one trace. Traces are read from the data directory (`~/.local/share/rnix/traces/` by default), so no daemon is required.

```
Usage: rnix trace [trace-id]
Arguments: [trace-id] — Optional trace identifier (0 or 1 argument)
```

Without arguments, lists all available traces. With a trace-id, shows the full span tree with timing and token usage.

**Subcommand: `rnix trace blame <trace-id>`**

Analyze a distributed trace to identify performance bottlenecks and error root causes. Shows critical path analysis, duration/token hotspots, and error propagation chains.

```
Usage: rnix trace blame <trace-id>
Arguments: <trace-id> — Trace identifier (exactly 1 argument)
```

**Examples:**

```
$ rnix trace
TRACE ID                            SPANS    DURATION  ROOT
──────────────────────────────────────────────────────────────────────
0f3a9c1e5b7d42688a1c3e5f7092b4d6        2      12.30s  analyzer

$ rnix trace 0f3a9c1e5b7d42688a1c3e5f7092b4d6
Trace: 0f3a9c1e5b7d42688a1c3e5f7092b4d6  |  2 spans  |  12.30s  |  4600 tokens

┌─ analyzer (PID 3)                      12.30s  3400 tok  ok
└─ writer (PID 4)                         5.10s  1200 tok  ok

$ rnix trace blame 0f3a9c1e5b7d42688a1c3e5f7092b4d6
```

### 4.16 rnix ctx-profile \<pid\> — Context Usage Analyzer

Analyze the context of a running or zombie agent process. Shows context classification (active/warm/cold/leaked), identifies top token consumers, and provides optimization suggestions.

```
Usage: rnix ctx-profile <pid>
Arguments: <pid> — Process ID (exactly 1 argument)
```

Requires a running daemon (context data lives in the daemon's memory).

**Example:**

```
$ rnix ctx-profile 1
$ rnix ctx-profile 1 --json
```

### 4.17 rnix ctx-growth \<pid\> — Context Growth Predictor

Predict token growth trend for a running agent process. Shows historical growth rate, predicts budget exhaustion timing, and displays alert status when remaining budget drops below 20%.

```
Usage: rnix ctx-growth <pid>
Arguments: <pid> — Process ID (exactly 1 argument)
```

Requires a running daemon (token history lives in the daemon's memory).

**Example:**

```
$ rnix ctx-growth 1
$ rnix ctx-growth 1 --json
```

### 4.18 rnix compose — Multi-Agent Orchestration

Manage multi-agent workflows defined in `.rnix/compose.yaml`. See [Compose](/guide/compose).

All three subcommands take `-f`, `--file` (default `.rnix/compose.yaml`).

**Subcommand: `rnix compose up`**

Parse the compose file, resolve dependencies, and spawn all agents in DAG order. Waits until every node has ended.

Exit codes: `0` all nodes succeeded, `1` a node failed, `2` the file is invalid or the run could not start.

**Subcommand: `rnix compose down`**

Stop the running or suspended agents that were started from this compose file. Other processes are not touched.

**Subcommand: `rnix compose resume`**

Resume one failed or suspended node, then run the nodes that depend on it. The other nodes are not run again.

```
Usage: rnix compose resume --node <name> [flags]
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--node` | `string` | — | Compose node to resume (required) |
| `--fork` | `bool` | `false` | Continue as a new process with a new UUID |
| `--from-step` | `int` | `0` | Continue from this step (`0` = last step) |
| `--dry-run` | `bool` | `false` | Show the plan without running anything |
| `--wait-timeout` | `duration` | `0` | Stop waiting for the resumed node after this time (`0` = no limit) |

**Examples:**

```
$ rnix compose up
$ rnix compose up -f my-workflow.yaml
$ rnix compose resume --node writer
$ rnix compose resume --node writer --dry-run
$ rnix compose down
$ rnix compose down -f my-workflow.yaml --json
```

### 4.19 rnix suspend \<pid\> — Suspend Agent Process

Suspend a running agent process. The current step is stopped, the progress is saved to disk, and the process enters the `Suspended` state. It stays there, even across daemon restarts, until you resume or kill it.

```
Usage: rnix suspend <pid>
Arguments: <pid> — Process ID (exactly 1 argument)
```

**Success Output:**

```
Process 1 suspended (checkpoint at step 3)
```

To pause an entire process tree, press `p` in the dashboard.

### 4.20 rnix resume \<pid|uuid\> — Resume Process

Continue a suspended process, or one that has ended (`Zombie` / `Dead`), from its saved conversation. The process gets a new PID. A running process cannot be resumed. The command needs a running daemon and returns at once; use [`rnix wait`](#rnix-wait) or `rnix log` to follow the process.

```
Usage: rnix resume [--fork] [--from-step N] [--new-input <text>] <pid|uuid>
Arguments: <pid|uuid> — Process ID or UUID (exactly 1 argument)
```

| Flag | Description |
|------|-------------|
| `--fork` | Resume into a **new** UUID instead of inheriting the original. The forked process records an `origin_uuid` lineage link, so the original UUID stays independently resumable (Git-style exploration). |
| `--from-step N` | Continue from step `N` instead of the last one. Use it with `--fork`: without it, a process that has a checkpoint can only continue from the checkpoint's step. `0` = last step. |
| `--new-input <text>` | Append this text as a new user turn after the historical context is restored, before reasoning continues — steer the resumed process with fresh input while keeping its full prior context. |

**Success Output:**

```
Process resumed: PID 5 (UUID 019746a0-1234-7000-8000-0000000a1b2c), continuing from step 3
```

A PID works for processes the running daemon knows; the UUID always works. Scripts and supervisors can only be resumed while they are suspended, and without any of these flags. See [Process Resume](/guide/process-resume) for the full resume / fork model and the Dashboard Lineage view.

### 4.21 rnix heartbeat — Heartbeat Monitor

The heartbeat monitor checks whether running processes still show signs of activity. It only reports stalled processes and never stops them. Suspended processes are skipped.

**Subcommand: `rnix heartbeat status`**

Show the monitor status and the processes that are currently stalled.

```
Usage: rnix heartbeat status
Arguments: None
```

```
Heartbeat Monitor: running
Check Interval: 30s
Total Stalled Detected: 0
No stalled processes.
```

### 4.22 rnix apply \<intent\> — Declarative Intent Decomposition

Declare a high-level intent. The system decomposes it into a sub-intent tree (Intent Tree), each sub-intent maps to one or more agent processes. In a terminal, you are shown the sub-tasks and asked before they run. With `--yes` or `--json`, or without a terminal, they run at once.

```
Usage: rnix apply <intent>
Arguments: <intent> — Intent string (exactly 1 argument)
```

**Flags:**

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--yes` | `-y` | `bool` | `false` | Skip confirmation and start execution immediately |
| `--update` | `-u` | `string` | `""` | Incremental update an existing intent |

With `--update`, performs incremental merge of new sub-intents into an existing intent tree without re-decomposing completed nodes.

**Examples:**

```
$ rnix apply "build a REST API for user management"
$ rnix apply "build a REST API" --yes
$ rnix apply "add comments feature" --update intent-1
```

### 4.23 rnix intent — Intent Management

Commands for managing declarative intent trees.

**Subcommand: `rnix intent status [intent-id]`**

Display the current state of an intent tree: overall progress, per-node completion, and active agents. Without an argument, shows all active intents.

```
Usage: rnix intent status [intent-id]
Arguments: [intent-id] — Optional intent identifier (0 or 1 argument)
```

**Subcommand: `rnix intent list`**

Display a table of all intents (active + completed).

```
Usage: rnix intent list
Arguments: None
```

**Subcommand: `rnix intent resume <intent-id>`**

Continue an intent whose state is `interrupted`, for example after it was suspended or the daemon stopped. The process that started the intent is resumed; sub-tasks that already finished are not run again.

```
Usage: rnix intent resume <intent-id>
Arguments: <intent-id> — Intent identifier (exactly 1 argument)
```

**Examples:**

```
$ rnix intent status
$ rnix intent status intent-1
$ rnix intent list --json
$ rnix intent resume intent-1
```

### 4.24 rnix skill — Skill Package Management

Install, update, and manage skills from the community registry.

**Subcommand: `rnix skill install <name> [name...]`**

Download and install one or more skills from the community skill registry. Inside a project they are installed to `.rnix/skills/`, elsewhere to `~/.config/rnix/skills/`. If any skill fails, the exit code is `1`.

```
Usage: rnix skill install <name> [name...]
Arguments: One or more skill names (minimum 1)
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--force` | `bool` | `false` | Force install even if already installed |
| `--global` / `-g` | `bool` | `false` | Install to user scope (`~/.config/rnix/skills/` or `~/.agents/skills/`) regardless of cwd |
| `--shared` | `bool` | `false` | Install to the agents namespace (`.agents/skills/`) for cross-tool interop with the agentskills.io ecosystem |

**Subcommand: `rnix skill search [keyword]`**

Search for skills in the community registry by keyword. Without arguments, browses all available skills.

```
Usage: rnix skill search [keyword]
Arguments: [keyword] — Optional search keyword (0 or 1 argument)
```

**Subcommand: `rnix skill update [name...]`**

Check for updates and update installed skills from the community registry. Without arguments, updates all installed community skills. Each skill is updated where it was installed.

```
Usage: rnix skill update [name...]
Arguments: Zero or more skill names
```

**Subcommand: `rnix skill list`**

List all locally available skills, including system built-in skills and community-installed skills.

```
Usage: rnix skill list
Arguments: None
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--global` / `-g` | `bool` | `false` | Only show skills under user scope (`~/.config/rnix/skills/` + `~/.agents/skills/`) |
| `--project` / `-p` | `bool` | `false` | Only show skills under project scope (`<projectDir>/.rnix/skills/` + `<projectDir>/.agents/skills/`) |

`--global` and `--project` are mutually exclusive.

**Examples:**

```
$ rnix skill install my-skill
$ rnix skill search code
$ rnix skill update
$ rnix skill list
```

### 4.25 rnix run \<script.ash\> — AgentShell Script Runner

Read and execute an AgentShell script file. Supports shebang (`#!/usr/bin/env -S rnix run`) for direct execution.

```
Usage: rnix run <script.ash> [args...]
Arguments: <script.ash> — Script file path (minimum 1 argument); additional arguments passed to the script
```

**Environment Variables Set:**

| Variable | Description |
|----------|-------------|
| `RNIX_SCRIPT_FILE` | Absolute path to the script file |
| `RNIX_SCRIPT_DIR` | Directory containing the script |
| `RNIX_ARGS` | All script arguments joined with spaces |
| `RNIX_ARG_0`, `RNIX_ARG_1`, … | Individual argument by index (0-based) |

`RNIX_ARGS` and `RNIX_ARG_*` are only set when arguments are given. If you interrupt a script with `Ctrl+C`, it is paused, `rnix` exits with `130` and prints the commands to resume or kill it.

**Example:**

```
$ rnix run deploy.ash
$ rnix run deploy.ash staging
$ rnix run deploy.ash -- --env staging  # arguments that start with "-" go after "--"
$ ./deploy.ash  # with shebang and chmod +x
```

### 4.26 rnix serve — OpenAI-Compatible HTTP Gateway

Start an OpenAI-compatible HTTP server that exposes registered LLM providers as standard API endpoints.

```
Usage: rnix serve
Arguments: None
```

**Flags:**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--port` | `int` | `8080` | HTTP listen port |

The server binds to `127.0.0.1` (localhost only). It loads the providers from the global `providers.yaml` and runs until interrupted, with a 5-second graceful shutdown period.

Every request must send `Authorization: Bearer <key>`. The key is the value of `RNIX_SERVE_TOKEN`; if that is not set, a new key is created for each run and printed.

Endpoints: `POST /v1/chat/completions` (sync and SSE streaming) and `GET /v1/models`. The `model` parameter accepts `provider:model`.

**Example:**

```
$ rnix serve --port 3000
Serving 2 providers on http://127.0.0.1:3000
API key for this run: <key> (set RNIX_SERVE_TOKEN to keep the same key)
```

### 4.27 rnix agtest \<file-or-dir\> — Agent Behavior Testing {#rnix-agtest}

Run declarative agent behavior regression tests defined in YAML files.

```
Usage: rnix agtest <file-or-dir>
Arguments: <file-or-dir> — Single YAML file or directory containing *.yaml files (exactly 1 argument)
```

**Flags:**

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--dry-run` | `bool` | `false` | Parse and validate only, do not execute tests |
| `--timeout` | `int64` | `60000` | Global timeout per test case in milliseconds |
| `--tier1` | `bool` | `false` | Enforce the Tier1 discipline (`agtest.ValidateTier1`): non-empty assertions, only `output` / `syscalls` assertions (no `quality`), and the `replay` provider. A violating suite is rejected before execution. |

**Output (text mode):**

```
[agtest] running 3 test case(s)...

  ✓ test-greeting (1.2s)
  ✗ test-analysis (3.5s)
    output: output does not contain "security"
      expected: security
      actual: ...
  - test-skip (skipped)

[agtest] 3 total, 1 passed, 1 failed, 1 skipped, 0 errors (4.7s)
```

**Example:**

```
$ rnix agtest tests/
$ rnix agtest test.yaml --dry-run
$ rnix agtest tests/ --timeout 120000 --json
$ rnix agtest tests/agtest/tier1/ --tier1        # PR-gate discipline
```

**Subcommand: `rnix agtest import <uuid>`**

Turn a persisted process run into a Tier1 regression-case skeleton — the "failure → case" workflow that closes the regression loop. Reads the process's `steps.jsonl` / `proc-info.json` / `events.jsonl` **directly from disk** (no daemon required) and writes a case-file + replay response-script pair for manual review.

```
Usage: rnix agtest import <uuid> [--out <dir>]
Arguments: <uuid> — Full UUID, last-6 short id (dashboard `~xxxxxx` convention), or a unique prefix (exactly 1 argument)
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--out` | `string` | `tests/agtest/imported` | Output directory for the generated case + response script |

The generated files are intentionally **not** wired into the Tier1 suite: the case has no live `assert:` block (only commented-out suggestions), so `agtest.ValidateTier1` rejects it until a human fills in real assertions. Ambiguous short-id / prefix matches are reported with the candidate list rather than silently picking the first. Review the output, then move both files into `tests/agtest/tier1/` under the next `NN-slug` ordinal.

```bash
$ rnix agtest import a1b2c3                                  # last-6 short id
$ rnix agtest import a1b2c3d4-e5f6-4789-a012-3456789abcde    # full uuid
$ rnix agtest import a1b2c3 --out /tmp/imported              # override output dir
```

See [Testing › Agent Behavior Regression (agtest)](/guide/testing#agent-behavior-regression-agtest) for the full two-tier framework and failure-to-case workflow.

### 4.28 rnix reputation \[agent\] — Agent Reputation Scores

Show reputation scores based on historical SLA evaluation results. Without arguments, lists all agents in a table. With an agent name, shows detailed information.

```
Usage: rnix reputation [agent]
Arguments: [agent] — Optional agent name (0 or 1 argument)
```

**Table Output (listing mode):**

```
AGENT                SCORE  SUCCESS  AVG TOKENS  AVG DURATION  RECORDS  TREND
code-reviewer         0.85   92.0%       1,234        3200ms       15  improving
```

**Detail Output (single agent):**

```
Agent: code-reviewer
Score: 0.85
Success Rate: 92.0%
Avg Token Usage: 1,234
Avg Duration: 3200ms
Total Records: 15
Trend: improving
```

### 4.29 rnix lineage \<pid\> — Stem Agent Differentiation Lineage

Show the complete differentiation path from stem agent to current specialized form. Displays each skill loading step with timestamp and trigger reason.

```
Usage: rnix lineage <pid>
Arguments: <pid> — Process ID (exactly 1 argument)
```

**Example:**

```
$ rnix lineage 42
Lineage for PID 42

[1] 2026-03-15 10:00:00  initial differentiation
    Skills: code-analysis
    Trigger: "Analyze the code"
    Source: keyword-match

[2] 2026-03-15 10:01:30  progressive specialization
    Skills: code-analysis, testing
    Trigger: "Also write tests"
    Source: specialize
```

### 4.30 rnix topology — Collaboration Topology

Show agent collaboration topology and reinforced paths.

```
Usage: rnix topology
Arguments: None
```

**Output Sections:**

- **NODES** — Agent name, reputation score, connection count
- **EDGES** — From/to agent, spawn count, message count, total interactions, reinforced marker
- **REINFORCED PATHS** — High-frequency collaboration paths identified by the system

**Example:**

```
$ rnix topology
Collaboration Topology (3 agents, 4 edges)

NODES:
AGENT                REPUTATION  CONNECTIONS
code-analyst               0.85            3

EDGES:
FROM                 TO                   SPAWN  MSG  TOTAL  REINFORCED
code-analyst         test-writer              5    2      7  *
```

### 4.31 rnix synergy — Skill Synergy Combinations

Skill synergy combination management.

**Subcommand: `rnix synergy list`**

Show historical performance data for skill combinations. Displays success rates, token usage, and recommendations.

```
Usage: rnix synergy list
Arguments: None
```

**Output Columns:**

| Column | Description |
|--------|-------------|
| SKILLS | Comma-separated skill combination |
| SUCCESS | Success rate percentage |
| AVG TOKENS | Average token usage |
| EXECUTIONS | Total execution count |
| VS SOLO | Success rate difference vs individual skills |
| TOKEN GAIN | Token usage improvement percentage |
| STATUS | `recommended` if the combination is recommended |

**Example:**

```
$ rnix synergy list
$ rnix synergy list --json
```

### 4.32 rnix immune — Adaptive Immune Security

Adaptive immune security management.

**Subcommand: `rnix immune status`**

Show immune daemon status, behavior profiles, alerts, and suspended processes.

```
Usage: rnix immune status
Arguments: None
```

**Output:** Running status, profile count, active monitors, threat memory, behavior profile table (agent template, samples, token rate, duration, last updated), alerts with remediation actions, and suspended process list.

**Subcommand: `rnix immune resume <pid>`**

Resume a previously suspended process.

```
Usage: rnix immune resume <pid>
Arguments: <pid> — Process ID (exactly 1 argument)
```

**Subcommand: `rnix immune similarity [agent-name]`**

Show capability similarity for an agent, listing other agents with similar skill profiles.

```
Usage: rnix immune similarity [agent-name]
Arguments: [agent-name] — Optional agent name (0 or 1 argument)
```

**Subcommand: `rnix immune forget [template]`**

Remove learned threat signatures from the immune threat memory — the corrective handle when a signature was learned from a false positive.

```
Usage: rnix immune forget [template] [--metric <syscall>] | --all
```

| Flag | Description |
|------|-------------|
| `--metric` | Only remove the signature for one metric (syscall name) |
| `--all` | Clear the entire threat memory (cannot be combined with a template or `--metric`) |

Threat signatures are stored per project, deduplicated, and expire after `threat_ttl_days` (default 30) with a cap of `max_threats` (default 500).

**Examples:**

```
$ rnix immune status
Immune Daemon: running (uptime: 5m30s)
Mode: enforce
Security: OK
Profiles: 3
Active Monitors: 2
Threat Memory: 0 signatures

$ rnix immune resume 42
$ rnix immune similarity code-analyst
$ rnix immune forget sa-orchestrator --metric Write
```

### 4.33 rnix config — Configuration Management {#rnix-config}

Inspect active daemon configuration.

```
Usage: rnix config [command]
Subcommands:
  show    Show active daemon configuration
```

**Subcommand: `rnix config show`**

Display the active feature profile and individual feature flags. Attempts to connect to the running daemon first; falls back to reading the global config file (`~/.config/rnix/config.yaml`) if the daemon is not running.

```
Usage: rnix config show
Arguments: None
```

**Daemon Running — Output Example:**

```
Feature Profile: adaptive
  compaction:     true
  diff_memory:    true
  discover_skill: true
  immune:         false
  planning:       true
  replan:         true
  spawn:          true
  specialize:     true
  stem_matcher:   true
```

**Daemon Not Running — Fallback Output Example:**

```
Feature Profile: full (from config, daemon not running)
  compaction:     true
  diff_memory:    true
  discover_skill: true
  immune:         true
  planning:       true
  replan:         true
  spawn:          true
  specialize:     true
  stem_matcher:   true
```

Feature flags are always listed in alphabetical order.

> **Note**: The feature profile can be overridden via the `RNIX_FEATURE_PROFILE` environment variable. See [Feature Profiles](/guide/configuration#feature-profiles) for configuration details.

---

### 4.34 rnix mcp — MCP Server Inspection {#rnix-mcp}

Inspect and validate [Model Context Protocol](/guide/mcp-integration) (MCP) server mounts on the running daemon.

```
Usage: rnix mcp [command]
Subcommands:
  list           List active MCP server mounts on the daemon
  test <name>    Probe a configured server (connect → tools/list → resources/list → prompts/list)
  logs <name>    Show captured stderr of a mounted MCP server
  reload         Re-read mcp.yaml and refresh the daemon's MCP registry
```

**Subcommand: `rnix mcp list`**

List the MCP mounts the daemon currently holds. This is a pure read: when the daemon is not running it prints a friendly empty list and exits `0` (consistent with `rnix ps`).

```
Usage: rnix mcp list
Arguments: None
```

**Subcommand: `rnix mcp test <name>`**

Run a one-shot probe against a server declared in `mcp.yaml`. The probe spins up a fresh transport on the daemon, walks four stages — `connect` / `tools_list` / `resources_list` / `prompts_list` — then tears it down, leaving no mount in the registry. This command **requires the daemon to be running** (the transport must live in the daemon's process tree to avoid orphan subprocesses), so a daemon-down state exits `1`.

```
Usage: rnix mcp test <name>
Arguments: <name> — MCP server name from mcp.yaml (exactly 1 argument)
```

**Subcommand: `rnix mcp logs <name>`**

Print the most recent 256 stderr lines captured from a mounted MCP server's child process — the first place to look when an MCP tool starts failing (e.g. `npx error: ENOENT`, `chromium not found`). Like `mcp list`, this is a pure read: daemon-down prints a hint and exits `0`; an unknown / unmounted server name exits `1` with the list of available servers.

```
Usage: rnix mcp logs <name>
Arguments: <name> — Mounted MCP server name (exactly 1 argument)
```

**Subcommand: `rnix mcp reload`**

Re-parse `mcp.yaml` and swap the daemon's MCP server registry without a restart. Run this after editing `mcp.yaml` (adding / removing / re-configuring a server) so `mcp test` and future mounts see the change immediately. It refreshes the lookup table only — already-mounted servers are left untouched. Like `mcp test`, this **requires the daemon to be running**, so daemon-down exits `1`. A bad `mcp.yaml` leaves the previous registry intact and reports the parse error.

```
Usage: rnix mcp reload
Arguments: None
```

---

### 4.35 rnix check — Subsystem Diagnostics {#rnix-check}

Run targeted environment / configuration checks for a single rnix subsystem (currently `mcp`). This is distinct from `rnix doctor`, which focuses on LLM-provider health.

```
Usage: rnix check [command]
Subcommands:
  mcp    Verify MCP runtime prerequisites (node, npx, optional Chromium)
```

**Subcommand: `rnix check mcp`**

Check that the host has the binaries needed to run the MCP servers declared in the global `mcp.yaml`. It probes `node` + `npx` by default; if any server references `playwright`, it additionally probes for a Chromium install (`npx playwright install chromium`). Reports a `pass` / `warn` / `fail` status — a `fail` exits `1`.

```
Usage: rnix check mcp
Arguments: None
```

---

### 4.36 rnix doctor — LLM Provider Health Diagnostics {#rnix-doctor}

Run environment health checks across rnix configuration and each configured LLM provider. This is the LLM-provider counterpart to [`rnix check`](#rnix-check) (which focuses on subsystem prerequisites like MCP). It reports cwd, command resolvability, auth mode, and — with `--probe` — a live `"Respond with hello."` probe per provider. Reports a `pass` / `warn` / `fail` status. API keys are resolved from the project `.env` files exactly as a spawn resolves them (`.env` → `.env.local` → `.env.{RNIX_ENV}` → `.env.{RNIX_ENV}.local`, then the daemon environment), so keys that live only in `.env` are found. Project-level providers are checked too.

**Exit codes:** `0` pass / `1` fail / `2` warnings only.

```
Usage: rnix doctor [--probe] [--provider <name>] [--json]
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--probe` | `bool` | `false` | Run a live hello probe per provider (small token usage; billed) |
| `--provider` | `string` | `""` | Only check the named provider (matches `providers.yaml`) |
| `--json` | `bool` | `false` | Machine-readable output |

**Examples:**

```bash
rnix doctor                    # static checks only
rnix doctor --probe            # include live hello probe (billed)
rnix doctor --provider claude  # check a single provider
rnix doctor --json             # machine-readable output
```

---

### 4.37 rnix gc — Garbage-Collect Process Data {#rnix-gc}

Remove the data of ended processes (by default under `~/.local/share/rnix/`) that exceeds the retention policy: `gc.retention_days` and `gc.max_entries` in `~/.config/rnix/config.yaml`. If neither is set, process data is kept forever. The daemon must be running. Running and Suspended processes are **never** eligible — gc cannot kill live work. Bulk operations (more than 100 candidates) prompt for confirmation unless `--force` or `--json` is provided.

```
Usage: rnix gc [--dry-run] [--force] [--json]
```

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--dry-run` | `bool` | `false` | Preview candidates without deleting |
| `--force` | `bool` | `false` | Skip confirmation for bulk deletes (>100 entries) |
| `--json` | `bool` | `false` | Emit JSON output (implies `--force`) |

**Examples:**

```bash
rnix gc --dry-run        # Preview candidates without deleting
rnix gc                  # Interactive cleanup
rnix gc --force          # Skip confirmation
rnix gc --json           # Machine-readable output (implies --force)
```

---

## 10. VFS Path Extensions

### 10.1 /dev/llm/* — Multi-Provider Devices

Each provider in `providers.yaml` is registered as `/dev/llm/<name>`. `rnix init` creates these three:

| Path | Driver | Description |
|------|--------|-------------|
| `/dev/llm/deepseek` | `openai` | DeepSeek API (default provider) |
| `/dev/llm/claude` | `claude-cli` | Claude Code CLI |
| `/dev/llm/cursor` | `cursor-cli` | Cursor CLI |

Add your own with any of these drivers: `claude-cli`, `cursor-cli`, `qwen-cli`, `codex-cli`, `openai` (also for OpenAI-compatible APIs), `openai-responses`, `anthropic` and `gemini`. See [LLM Providers](/guide/llm-providers).

### 10.2 /mnt/mcp/* — MCP Mount Points

Auto-mounted during Spawn, format `/mnt/mcp/{pid}-{serverName}`. Sub-paths map to MCP protocol operations (see [VFS Path Specification](/reference/vfs) for the sub-paths).

### 10.3 /dev/memory/* — Memory Devices

Persistent knowledge management for agents. Three sub-devices:

| Path | Tool | Description |
|------|------|-------------|
| `/dev/memory/commit` | `MemoryCommit` | Write persistent knowledge entries (add/replace/remove/snapshot/capacity) |
| `/dev/memory/recall` | `MemoryRecall` | Search historical conversations and extracted knowledge (read-only) |
| `/dev/memory/profile` | `MemoryProfile` | Manage user profile (role, preferences, expertise) |

See [VFS Path Specification](/reference/vfs) for detailed request formats.

### 10.4 /dev/tasks — Task Management

A task list for the agent, with the tools `TaskCreate`, `TaskUpdate`, `TaskList` and `TaskGet`.

### 10.5 /dev/tty — Interactive User Q&A

Lets agents ask the user questions during execution with `AskUserQuestion`. The agent waits for the answer.

### 10.6 /dev/skills/manage — Dynamic Skill Management

Lets agents create, patch or delete skills with `SkillManage`.

### 10.7 /dev/web — Web Access

`WebFetch` fetches a URL and converts HTML to markdown. `WebSearch` searches the web, with domain filtering.

### 10.8 /dev/lsp — LSP Code Intelligence

Code intelligence through language servers. Supports `goToDefinition`, `findReferences`, `hover`, `documentSymbol`, and more.

### 10.9 /dev/cron — Scheduled Jobs

Manages scheduled jobs with `CronCreate`, `CronList` and `CronDelete`. When a job triggers, it spawns a new agent process with the configured intent.

---

## 11. Extended Type Reference

### 11.1 Signals

| Constant | Value | Description |
|----------|-------|-------------|
| `SIGTERM` | `1` | Termination signal (graceful shutdown) |
| `SIGKILL` | `2` | Force kill |
| `SIGINT` | `3` | Interrupt signal |
| `SIGPAUSE` | `4` | Pause reasoning loop |
| `SIGRESUME` | `5` | Resume reasoning loop |

### 11.2 Unified Reasoning Loop

In each step the LLM chooses what to do next: `tool_call`, `plan`, `spawn`, `complete`, `specialize`, `discover_skill`, `replan` or `text`. `planning: true/false` in `agent.yaml` (default true) controls whether planning is available.

A circuit breaker ends the process after 3 identical tool errors in a row (8 for timeouts), or after 6 accumulated tool errors. `NOT_FOUND` and `PERMISSION` errors do not count, and every success lowers the accumulated count.

### 11.3 Process Exit Codes {#process-exit-codes}

These are the exit codes of an agent process, as returned by [`rnix wait`](#rnix-wait). For the exit codes of the `rnix` command itself, see section 4.1.

| Code | Reason | Description |
|------|--------|-------------|
| `0` | `completed` | Normal completion |
| `1` | `completed_with_N_failed_children` | The process finished, but N child processes failed |
| `1` | `circuit_breaker: ...` | Too many tool errors |
| `1` | `max steps exceeded` | `--max-steps` was reached |
| `1` | `interrupted` | The process was stopped by a signal |
| `1` | `no answer: ...` / `empty_llm_response` | The model returned no usable answer |
| `1` | Error description | Any other error |
| `2` | `suspended: budget_exhausted` | The token or cost limit was reached |
| `2` | `suspended: loop_detected` | The same action kept producing the same result (2× `loop_threshold`) |
| `2` | `suspended: quota_exhausted` | The provider's quota is used up. Resumes by itself when the provider reported a reset time, otherwise resume it manually |
| `2` | `suspended: user_suspended` | Suspended by the user |
| `2` | `suspended: daemon_shutdown` | The daemon stopped. Resumes by itself when the daemon starts again |
| `2` | `max_turns_reached` | The agent CLI of a CLI provider used up its turns. The process has ended |
| `3` | `suspended: context_full` | The context is full, even after compaction |

Suspended processes keep their progress; continue them with `rnix resume`.
