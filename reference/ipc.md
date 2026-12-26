## 5. IPC Architecture

### 5.1 Daemon Lifecycle

Rnix uses a daemon architecture: a single background daemon holds the unique kernel instance and process table; all CLI commands act as clients communicating via Unix domain socket.

**Auto-start (`EnsureDaemon`):**

1. CLI command calls `EnsureDaemon()`
2. Attempts to connect to the existing daemon and sends `ping`
3. On failure, starts a new daemon process (`rnix daemon --internal`, `setsid` independent session)
4. Polls for readiness (retries every 100ms for 3 seconds; keeps waiting up to 60 seconds while the new process is still starting)
5. Returns the connected `*Client`

**Auto-stop (Idle Timeout):**

- Default timeout: 60 seconds (`DefaultIdleTimeout`)
- Stop condition: no created, running or suspended processes, no active connections, and no scheduled cron jobs
- Check interval: every 5 seconds (`idleCheckEvery`)
- The timer restarts whenever one of these conditions is not met

**Manual Stop:**

```bash
rnix daemon stop
```

**Startup Files:**

- A socket file left behind by a daemon that crashed is removed by the next daemon when it starts
- The daemon writes its PID to `rnix.pid` and its error output to `daemon-stderr.log`, both next to the socket (for diagnostic purposes)

### 5.2 Socket Path Rules

Socket path is determined by the following priority:

1. **`$XDG_RUNTIME_DIR/rnix/rnix.sock`** — e.g., `/run/user/1000/rnix/rnix.sock`
2. **`/tmp/rnix-{uid}/rnix.sock`** — fallback in the system temporary directory (when `$XDG_RUNTIME_DIR` is not set)

Directory permissions: `0700` (accessible only by the current user). The directory must belong to the current user.

Tests can inject a custom path via the `SocketPathOverride` variable.

### 5.3 NDJSON Protocol

IPC communication uses the NDJSON (Newline Delimited JSON) format, one JSON object per line.

**Request Format:**

```json
{"method": "list_steps", "payload": {"pid": 1}}
```

| Field | Type | Description |
|------|------|------|
| `method` | `string` | Request method (see [5.4 Method Enum](#_5-4-method-enum)) |
| `payload` | `object` | Method-specific request parameters (optional) |

**Response Format:**

```json
{"ok": true, "payload": {...}}
{"ok": false, "error": {"code": "...", "message": "..."}}
```

| Field | Type | Description |
|------|------|------|
| `ok` | `bool` | Whether the request succeeded |
| `payload` | `object` | Method-specific response data (on success) |
| `error` | `object` | Structured error information (on failure) |

A request line may be at most 1 MiB. A malformed request, an unknown method or a line that is too long returns an `INVALID` error, and the connection is closed.

### 5.4 Method Enum

| Method | Type | Payload Type | Description |
|--------|------|-------------|------|
| `ping` | Request-Response | — | Liveness check, returns version |
| `daemon_status` | Request-Response | — | Daemon version, PID, start time and feature profile |
| `spawn` | Streaming | `SpawnRequest` | Creates a process, streams progress events |
| `spawn_pipeline` | Streaming | `SpawnPipelineRequest` | Runs several agents as a pipeline |
| `exec_script` | Streaming | `ExecScriptRequest` | Runs an AgentShell script |
| `list_procs` | Request-Response | — | Gets the list of processes in the process table |
| `list_all_procs` | Request-Response | `ListAllProcsRequest` | Gets the list of all processes including history; optional `offset` and `limit` |
| `wait` | Request-Response | `WaitRequest` | Waits for a process to finish, returns its exit code |
| `kill` | Request-Response | `KillRequest` | Sends a signal to a process |
| `signal_tree` | Request-Response | `SignalTreeRequest` | Sends a signal to a process and all descendants |
| `pause_subtree` | Request-Response | `PauseSubtreeRequest` | Suspends a process and its running descendants |
| `resume_subtree` | Request-Response | `ResumeSubtreeRequest` | Continues a process and its suspended descendants |
| `suspend` | Request-Response | `SuspendRequest` | Suspends a single running process |
| `resume` | Request-Response | `ResumeRequest` | Resumes a suspended or finished process, or forks it |
| `list_resumable` | Request-Response | — | Lists processes that can be resumed from on-disk history |
| `compact` | Request-Response | `CompactRequest` | Manually compacts a process's context |
| `answer_user` | Request-Response | `AnswerUserRequest` | Delivers a user's answer to a pending `ask_user` prompt |
| `list_events` | Request-Response | `ListEventsRequest` | Lists events for a process (from disk for dead processes) |
| `attach_debug` | Streaming | `AttachDebugRequest` | Subscribes to a SyscallEvent stream |
| `attach_log` | Streaming | `AttachLogRequest` | Subscribes to a process's reasoning log |
| `get_step_detail` | Request-Response | `GetStepDetailRequest` | Retrieves a single step record |
| `list_steps` | Request-Response | `ListStepsRequest` | Lists all step summaries for a process |
| `get_raw_capture` | Request-Response | `GetRawCaptureRequest` | Retrieves raw LLM request/response captures; streams them when `stream` is true |
| `get_proc_detail` | Request-Response | `GetProcDetailRequest` | Gets detailed process information |
| `shutdown` | Request-Response | — | Gracefully shuts down the daemon |

There are additional intent / trace / mcp / gdb / record / gc and other operational methods — for the complete enum see `ipc/protocol.go` (the `Method` constants).

**SpawnRequest:**

```json
{"intent": "Analyze code", "agent": "code-analyst", "model": "deepseek-flash", "max_steps": 10}
```

**KillRequest:**

```json
{"pid": 1, "signal": 1}
```

`signal` defaults to SIGTERM (1) if omitted. `uuid` can be used instead of `pid`.

**SignalTreeRequest:**

```json
{"pid": 1, "signal": 4}
```

`signal` defaults to SIGPAUSE (4) if omitted. Resolves PID from UUID if `uuid` field is provided. Response: `{"affected": 3}` — number of processes that received the signal.

**ResumeRequest:**

```json
{"uuid": "01912345-6789-7abc-..."}
```

Optional fields: `fork` (continue as a new process with a new UUID), `from_step` (go back to an earlier step), `new_input` (extra instructions). Response: `{"pid": 5, "uuid": "...", "resumed_from_step": 3}`, plus `warning` when there is something the user should know.

**AttachDebugRequest:**

```json
{"pid": 1}
```

`uuid` can be used instead of `pid`.

**PingResponse:**

```json
{"version": "0.20.0"}
```

The `version` field reflects the running daemon's build version (the value shown here is illustrative).

### 5.5 StreamEvent Streaming Protocol

Streaming methods (such as `spawn` and `attach_debug`) push events line by line using `StreamEvent`:

```json
{"type": "progress", "payload": {...}}
```

**StreamEventType Enum:**

| Type | Description | Use Case |
|------|------|---------|
| `progress` | Progress of the process | spawn stream |
| `complete` | Process completed or suspended itself | spawn stream |
| `error` | The request failed; payload is `{"code", "message"}` | All streams |
| `ask_user` | The agent asks a question; answer with `answer_user` | spawn stream |
| `syscall_event` | SyscallEvent | attach_debug stream |
| `log_entry` | Reasoning log entry | attach_log stream |
| `raw_capture` | Raw LLM request/response | get_raw_capture with `stream` |
| `eof` | End-of-stream marker | attach_debug, attach_log and get_raw_capture streams |

Intent execution and gdb sessions use their own types with the `intent_` and `gdb_` prefixes.

**ProgressPayload Structure (spawn stream):**

| Field | Type | Event | Description |
|------|------|------|------|
| `event` | `string` | All | `"spawn"`, `"step"`, `"step_complete"`, `"thinking"`, `"stem_diff"`, `"complete"`, `"error"` |
| `pid` | `PID` | All | Process ID |
| `intent` | `string` | spawn | User intent |
| `provider` | `string` | spawn | Resolved LLM provider name |
| `model` | `string` | spawn | Resolved model name |
| `uuid` | `string` | spawn | Process UUID |
| `step` | `int` | step, step_complete, thinking | Current step count |
| `total` | `int` | step | Maximum step count (omitted when there is no limit) |
| `action` | `string` | step_complete | Action type of the step |
| `summary` | `string` | step_complete | Short summary of the step |
| `has_error` | `bool` | step_complete | Whether the step failed |
| `duration_ms` | `float64` | step_complete | Duration of the step (milliseconds) |
| `thinking_text` | `string` | thinking | Thinking text |
| `result` | `string` | complete | Final result |
| `exit_code` | `int` | complete | Exit code (omitted when 0) |
| `exit_reason` | `string` | complete | Exit reason |
| `tokens_used` | `int` | complete | Token consumption |
| `error_message` | `string` | error | Error message |

**SyscallEventWire Structure (attach_debug stream):**

| Field | Type | Description |
|------|------|------|
| `timestamp_ms` | `int64` | Relative to process creation time (milliseconds) |
| `pid` | `PID` | Process ID |
| `syscall` | `string` | Syscall name |
| `args` | `map[string]any` | Call parameters |
| `result` | `any` | Return value |
| `error` | `string` | Error message |
| `duration_ms` | `float64` | Execution duration (milliseconds) |
| `trace_id` / `span_id` | `string` | Trace the event belongs to (omitted if there is none) |

### 5.6 Connection Reuse Semantics

The IPC Server uses a request-loop connection model:

**Most methods (such as `ping`, `list_procs`, `kill`):**

- After sending the Response, continues waiting for the next Request on the same connection
- Clients can send multiple requests on a single connection
- Use case: `EnsureDaemon()`'s `ping` liveness check shares the connection with subsequent operations

**Methods that take over the connection (`spawn`, `spawn_pipeline`, `exec_script`, `attach_debug`, `attach_log`, `attach_gdb`, `apply_intent`, `resume_watch`, `wait`):**

- The handler takes over the connection until the stream or the wait ends
- Afterwards the handler returns and the connection is closed
- No new requests are accepted on the same connection

**`shutdown` Method:**

- After sending the Response, asynchronously triggers `Shutdown()`; the handler returns and closes the connection

### 5.7 Spawn Streaming Protocol Example

```
Client → Server:  {"method":"spawn","payload":{"intent":"Analyze code","agent":"code-analyst"}}

Server → Client:  {"ok":true,"payload":{"pid":1,"uuid":"01912345-..."}}
Server → Client:  {"type":"progress","payload":{"event":"spawn","pid":1,"intent":"Analyze code","provider":"claude",...}}
Server → Client:  {"type":"progress","payload":{"event":"step","pid":1,"step":1}}
Server → Client:  {"type":"progress","payload":{"event":"step_complete","pid":1,"step":1,"action":"tool_call",...}}
Server → Client:  {"type":"progress","payload":{"event":"step","pid":1,"step":2}}
Server → Client:  {"type":"complete","payload":{"event":"complete","pid":1,"result":"Analysis result...","exit_reason":"completed","tokens_used":1234}}

(Connection closes; the IPC server reaps the Zombie process)
```

### 5.8 AttachDebug Streaming Protocol Example

```
Client → Server:  {"method":"attach_debug","payload":{"pid":1}}

Server → Client:  {"ok":true}
Server → Client:  {"type":"syscall_event","payload":{"timestamp_ms":13,"pid":1,"syscall":"Open","args":{"flags":2,"path":"/dev/llm/claude"},"result":3,"duration_ms":1.0}}
Server → Client:  {"type":"syscall_event","payload":{"timestamp_ms":14,"pid":1,"syscall":"Write","args":{"fd":3,"size":1234},"duration_ms":5200.0}}
Server → Client:  {"type":"syscall_event","payload":{"timestamp_ms":5214,"pid":1,"syscall":"Read","args":{"fd":3,"length":1048576},"result":892,"duration_ms":2.0}}
...
Server → Client:  {"type":"eof"}

(Process exits → DebugChan closed → sends eof → connection closed)
```

For a process that has already finished, the recorded events are streamed instead.

### 5.9 ProcInfoWire Pause Fields

The `ProcInfoWire` struct (used in `list_procs` and `list_all_procs` to serialize process information) includes pause state fields:

| JSON | Type | Description |
|------|------|-------------|
| `is_paused` | `bool` | Whether the process is suspended |
| `paused_at_ms` | `int64` | Unix millisecond timestamp when the suspension started (omitted if not suspended) |
| `paused_total_ms` | `int64` | Total time spent suspended before that (milliseconds) |

These fields let clients (CLI, dashboard) show the pause state and compute elapsed time without the suspended periods.

### 5.10 ProcInfoWire Accounting and Recovery Fields

These fields are omitted when they are empty or zero:

| JSON | Type | Description |
|------|------|-------------|
| `cum_input_tokens` | `int` | Lifetime input tokens (persisted, restored on resume) |
| `cum_cached_input_tokens` | `int` | Lifetime cache-read input tokens |
| `cum_cache_creation_input_tokens` | `int` | Lifetime cache-write input tokens |
| `cum_output_tokens` | `int` | Lifetime output tokens |
| `suspend_reason` | `string` | Why the process is suspended, e.g. `user_paused`, `quota_exhausted`, `context_full` |
| `resume_at_ms` | `int64` | For a quota suspension: when the server-declared window resets and the process auto-resumes (absent = manual resume only) |
| `exit_reason` / `exit_code` / `exit_code_set` | `string` / `int` / `bool` | Why and how a finished process ended; `exit_code` is only meaningful when `exit_code_set` is true |
| `result_partial` | `bool` | The result is partial (interrupted run); route on this instead of the `[partial]` text prefix |
| `compact_latched` | `bool` | Automatic compaction is paused after a failure; cleared by a successful manual compaction or resume |
| `thinking_binding_drop` | `bool` | Claude thinking-block recovery mode is active (persisted across resume) |
| `usage_provenance` | `string` | Where the token usage came from: `api_response` (API response) or `cli_stream` (CLI output) |

---

