## 1. Syscall Reference

### 1.1 Overview

The kernel interface is organized into these categories:

| Category | Calls | Responsibilities |
|---------|-------------|------|
| Process Management | `Spawn`, `Kill`, `Wait`, `ListProcs`, `GetPID` | Process creation, termination, waiting, querying |
| Context Management | `CtxAlloc`, `CtxRead`, `CtxWrite`, `CtxFree`, `Compact` | Context space allocation, read/write, release, compaction |
| File System | `Open`, `Read`, `Write`, `Close`, `Stat` | VFS device open, read/write, close, metadata query |
| Debugging | `SyscallEvent` recording | Automatic recording and tracing of calls |
| IPC | `Send`, `Recv`, `Pipe` | Inter-process message passing and pipes |
| Signals | `Signal`, `SignalTree`, `SigBlock`, `SigUnblock`, `SuspendSubtree`, `ResumeSubtree` | Signal delivery, blocking, pausing process trees |
| Mounts | `Mount`, `Unmount`, `ListMounts` | MCP server mounts |
| Concurrency | `SpawnThread`, `JoinThread`, `SpawnCoroutine`, `Yield`, `ResumeCoroutine` | Threads and coroutines inside a process |
| Supervision | `SpawnSupervisor` | Supervisor trees |

These are Go interfaces inside the daemon. `Send`, `Recv`, `Pipe`, `SigBlock`, `SigUnblock`, and the concurrency calls have no tool, command, or IPC method: only Go code inside the kernel can use them. Agents reach the others through tools; CLI commands and external programs reach them through [IPC](/reference/ipc).

Kernel calls return a structured `*SyscallError` on failure, containing the syscall name, PID, device path, underlying error, and an error code. Context and file system calls return `ContextError` and `VFSError` with the same error codes. See [Error Handling](/reference/errors).

Calls are recorded as `SyscallEvent` (see [1.5 Debugging](#_1-5-debugging-debugger)).

### 1.2 Process Management (ProcessManager)

#### Spawn

Creates and starts an agent process, which automatically enters the reasoning loop.

```
Signature: Spawn(intent string, agent *agents.AgentInfo, opts SpawnOpts) (PID, error)
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `intent` | `string` | User intent string |
| `agent` | `*agents.AgentInfo` | Agent definition (optional, `nil` means generic mode) |
| `opts` | `SpawnOpts` | Configuration options (see table below) |

**SpawnOpts Fields:**

This is not an exhaustive list; for the full definition see `kernel/kernel.go` (`SpawnOpts`).

| Field | Type | Default | Description |
|------|------|--------|------|
| `Model` | `string` | `""` | LLM model name (priority: CLI > Agent manifest > driver default) |
| `Provider` | `string` | `""` | LLM provider override (CLI `--provider`); `""` = Agent manifest > project `default_provider` > global `default_provider` > `claude` |
| `ReasoningEffort` | `string` | `""` | Per-spawn reasoning effort override; passed through verbatim; `""` = Agent manifest, then the provider's `reasoning_effort` |
| `FallbackModel` | `string` | `""` | CLI `--fallback-model` override; `""` = Agent manifest fallback |
| `FallbackProvider` | `string` | `""` | CLI `--fallback-provider` override; `""` = same-provider fallback |
| `SystemPrompt` | `string` | `""` | System prompt (when non-empty, placed before the Agent instructions) |
| `MaxTurns` | `int` | `0` | Maximum reasoning steps (`0` = Agent manifest `max_steps`, otherwise unlimited) |
| `MaxTokens` | `int64` | `0` | Per-process token budget (`0` = unlimited; `>0` = **suspend** when exhausted) |
| `MaxCost` | `float64` | `0` | Per-process cost budget in USD (`0` = unlimited; `>0` = **suspend** when exhausted) |
| `ContextBudget` | `int` | `0` | Limit on the prompt tokens of a single step (`0` = Agent manifest, otherwise derived from the model's `context_window`). When exceeded, the context is compacted once; if it still does not fit, the process is suspended with `context_full`. Not checked for CLI providers |
| `CtxSize` | `int` | `0` | Optional cap on context message count (`0` = Agent manifest `ctx_size`, otherwise no cap) |
| `Depth` | `int` | `0` | Process-tree depth for the spawn-recursion guard (`0` = top-level; more than 4 is rejected) |
| `AllowedTools` | `[]string` | `nil` | Tool-name whitelist; `nil` = no constraint |
| `Tools` | `[]string` | `nil` | CLI `--tools`: narrows the tools the agent may use; an unknown tool name makes the spawn fail |
| `StepTimeout` | `time.Duration` | `0` | Time limit of one reasoning step (`0` = Agent manifest `step_timeout`, otherwise 5 minutes) |
| `CompactThreshold` | `float64` | `0` | Token usage % that triggers compaction (`0` = 80) |
| `GracePeriod` | `time.Duration` | `0` | Time a process gets to finish after `SIGTERM` (`0` = 10 seconds) |
| `StartStep` | `int` | `0` | Resume: start the reasoning loop from this step (`0` = normal start from 1) |
| `TimeoutMs` | `int64` | `0` | Timeout in milliseconds |
| `ParentPID` | `PID` | `0` | Parent process PID (`0` = top-level CLI spawn) |

**Return Value:** `(PID, error)`

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | Parent process does not exist (`ParentPID > 0` but lookup failed) |
| `INVALID` | Parent process has already ended |
| `INTERNAL` | Context allocation failed or system prompt setup failed |
| `DRIVER` | The provider cannot be resolved, or its LLM device cannot be opened |

**Behavior:**

1. Checks the depth limit and the tool restrictions
2. Creates a `Process` with a new PID and a UUID, and registers it with its parent
3. Computes the device and tool limits: the Agent's own limits intersected with the parent's
4. Builds the system prompt from the Agent instructions, Skills, project `AGENTS.md` and memory
5. `CtxAlloc` — allocates the context (no message cap by default) and appends the intent as the first user message
6. Opens `/dev/llm/<provider>` and keeps the FD for the LLM calls
7. Starts a goroutine: `Created -> Running`, which runs the `reasonStep` loop
8. Triggers the `OnSpawn` callback with the resolved provider and model

**Example:**

```go
pid, err := kern.Spawn("Analyze code", agentInfo, kernel.SpawnOpts{
    Model:    "sonnet",
    MaxTurns: 5,
})
```

---

#### Kill

Sends a signal to the target process.

```
Signature: Kill(pid PID, signal Signal) error
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `pid` | `PID` | Target process ID |
| `signal` | `Signal` | `SIGTERM(1)`, `SIGKILL(2)`, `SIGINT(3)`, `SIGPAUSE(4)`, or `SIGRESUME(5)` |

**Return Value:** `error`

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | Process does not exist |
| `INVALID` | Signal value outside the valid range `SIGTERM(1)`..`SIGRESUME(5)` |
| `INTERNAL` | The signal could not be delivered |

**Idempotency:** Killing a process already in Zombie or Dead state is a no-op and does not return an error.

**Behavior:**

- `SIGTERM` — cancels the current LLM call and gives the process a grace period (10 seconds by default) to finish.
- `SIGKILL` / `SIGINT` — cancel the process immediately.
- `SIGPAUSE` / `SIGRESUME` — suspend or resume the process together with its descendants.
- A termination signal to a **Suspended** process ends it directly. `SIGPAUSE` and `SIGRESUME` sent with `Kill` to a suspended process have no effect; resume it with `Signal` or `rnix resume`.

**Example:**

```go
err := kern.Kill(1, types.SIGTERM)
```

---

#### Wait

Blocks until the target process ends, then performs the full resource release sequence.

```
Signature: Wait(pid PID) (ExitStatus, error)
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `pid` | `PID` | Target process ID |

**Return Value:** `(ExitStatus, error)`

`ExitStatus` structure:

| Field | Type | Description |
|------|------|------|
| `Code` | `int` | Exit code (`0` = normal, non-zero = abnormal) |
| `Reason` | `string` | Human-readable exit reason |
| `Result` | `string` | Final output of the process |
| `Err` | `error` | Underlying error (`nil` on normal exit) |

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | Process does not exist |

**Behavior:** Blocks until the process ends, then triggers `reapProcess` (see [Resource Release Order](/reference/process-model)). If the process is suspended and later resumed, `Wait` keeps waiting for the resumed one. `reapProcess` runs only once, even if `Wait` and the background reaper are called concurrently.

**Example:**

```go
exit, err := kern.Wait(1)
fmt.Printf("exit code: %d, reason: %s\n", exit.Code, exit.Reason)
```

---

#### ListProcs

Returns a snapshot list of all processes.

```
Signature: ListProcs() []ProcInfo
```

**Parameters:** None

**Return Value:** `[]ProcInfo`

**ProcInfo Structure (main fields):**

| Field | Type | Description |
|------|------|------|
| `PID` | `PID` | Process ID |
| `UUID` | `string` | Stable process identifier; kept across resume and daemon restarts |
| `PPID` | `PID` | Parent process ID |
| `State` | `ProcessState` | Process state |
| `Intent` | `string` | User intent |
| `Skills` | `[]string` | Skill name list |
| `TokensUsed` | `int` | Cumulative token consumption |
| `CreatedAt` | `time.Time` | Creation time |
| `CtxID` | `CtxID` | Context ID |
| `Result` | `string` | Final output result |
| `AllowedDevices` | `[]string` | Device permission whitelist |
| `Provider` | `string` | Resolved LLM provider name |
| `Model` | `string` | Resolved model name |
| `SuspendReason` | `string` | Why the process is suspended |
| `ExitCode` / `ExitReason` | `int` / `string` | Exit status of an ended process |

**Behavior:** Iterates the process table, acquires a lock on each process to read a snapshot. The return value is a value copy with no references to the process objects.

**Example:**

```go
procs := kern.ListProcs()
for _, p := range procs {
    fmt.Printf("PID %d: %s (%s)\n", p.PID, p.Intent, p.State)
}
```

---

#### GetPID

Gets the current process PID, similar to Unix's `getpid(2)` system call.

```
Signature: Process.GetPID() PID
```

**Return Value:** The caller's own process PID (`types.PID`).

**Behavior:** Implemented as a method on `Process` (rather than a `ProcessManager` interface method), because PID is an immutable property of the process itself. PID does not change after creation, so no locking is required.

---

### 1.3 Context Management (ContextManager)

#### CtxAlloc

Allocates a new context space.

```
Signature: CtxAlloc(size int) (CtxID, error)
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `size` | `int` | Maximum number of messages; `<= 0` = no cap |

**Return Value:** `(CtxID, error)`

**Default Value:** `0` (no cap). Context pressure is measured in tokens, not message count; set a positive `size` (from `ctx_size`) only if you need a hard limit on messages.

**Behavior:** Allocates a globally incrementing `CtxID`, creates an empty `Context` object (`Messages` is an empty slice, `MaxSize` is the specified value).

**Example:**

```go
cid, err := ctxMgr.CtxAlloc(0)
```

---

#### CtxRead

Reads context content.

```
Signature: CtxRead(cid CtxID, offset int, length int) ([]byte, error)
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `cid` | `CtxID` | Context ID |
| `offset` | `int` | Message start index (0-based) |
| `length` | `int` | Number of messages to read |

**Special Usage:** `offset=0, length=0` reads all content.

**Return Value:** `([]byte, error)` — JSON-serialized context

**Return Format:**

```json
{
  "system_prompt": "...",
  "messages": [
    {"role": "user", "content": "..."},
    {"role": "assistant", "content": "..."}
  ]
}
```

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | Context does not exist |
| `INTERNAL` | JSON serialization failed |

**Example:**

```go
data, err := ctxMgr.CtxRead(cid, 0, 0) // Read all
```

---

#### CtxWrite

Writes a message to the context.

```
Signature: CtxWrite(cid CtxID, offset int, data []byte) error
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `cid` | `CtxID` | Context ID |
| `offset` | `int` | `0` = append new message; `1..N` = overwrite the `offset`-th message (1-based index, corresponds to `Messages[offset-1]`) |
| `data` | `[]byte` | JSON-serialized `Message` |

**Message Format:**

```json
{"role": "system|user|assistant|tool", "content": "...", "tool_call_id": "..."}
```

**Role Enum:** `system`, `user`, `assistant`, `tool`

**Return Value:** `error`

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | Context does not exist |
| `INTERNAL` | JSON parsing failed, message cap reached (when `offset=0` and a cap is set), offset out of bounds (`offset < 0` or `offset > len(Messages)`) |

**Example:**

```go
msg := `{"role": "user", "content": "Analyze code"}`
err := ctxMgr.CtxWrite(cid, 0, []byte(msg)) // Append message
```

---

#### CtxFree

Releases context space.

```
Signature: CtxFree(cid CtxID) error
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `cid` | `CtxID` | Context ID |

**Return Value:** `error`

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | Context does not exist |

**Example:**

```go
err := ctxMgr.CtxFree(cid)
```

---

#### CtxCompact

Compacts the context by summarizing historical messages, freeing token capacity.

```
Signature: Compact(cid CtxID, opts CompactOpts) (*CompactResult, error)
```

To compact a running process from outside, use the IPC `compact` method:

```json
{"method": "compact", "payload": {"pid": 7, "custom_instructions": "Keep all file paths"}}
```

**Request:**

| Field | Type | Description |
|------|------|------|
| `pid` | `PID` | Target process ID; the process must be running |
| `custom_instructions` | `string` | Optional extra instructions for the summarization LLM |

**Response:**

| Field | Type | Description |
|------|------|------|
| `pre_tokens` | `int` | Token count before compaction |
| `post_tokens` | `int` | Token count after compaction |
| `restored` | `[]string` | Kinds of restored items: `file`, `skill`, `plan` |

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | Process does not exist |
| `INTERNAL` | Process is not running, a compaction is already in progress, the LLM summarization failed, or the context has fewer than 2 messages |

**Triggers:**

Automatic compaction is driven by token usage. It does not run for CLI providers, which manage their own context:

| Trigger | Condition | Config Field |
|---------|-----------|-------------|
| `token_threshold` | Token usage exceeds threshold (scale = model `context_window` × 0.9, or 200k when unset) | `CompactThreshold` (default: `80.0`%) |
| `precompact` | Not enough room for the upcoming tool results; only reachable when an explicit `ctx_size` cap is set | Automatic |
| `context_full` | A step's input exceeds `context_budget` | `ContextBudget` |
| `context_length` | The provider rejects a request as too long | Automatic |
| `context_full_resume` | A process suspended with `context_full` is resumed | Automatic |
| `manual` | Via IPC `compact` method | — |

**Landing point and gates (automatic compaction):**

- **Landing below the threshold** — when old tool outputs are cleared without calling the LLM (early reclaim, or the fallback after a failed compaction), the target is `threshold / 1.5` (53.3% at the default 80%). If that much cannot be freed, nothing is changed, so the prompt cache is not invalidated for little gain.
- **Pre-check** (`token_threshold` only) — before calling the LLM, compaction is skipped when the reclaimable history (minus what will be restored) is under 5% of the history.
- **Smaller requests** — tool outputs in the summarization request are truncated to 600 tokens each; the real context is not modified.
- **Failure latch** — after one automatic compaction failure, automatic compaction pauses for that process (`compact_latched` in the IPC process info, plus a `CompactLatch` event). A successful manual compaction re-enables it; resume clears it. Failure events carry `failure_kind`: `timeout`, `cancelled` or `other`. A cancelled compaction (the process was paused or stopped) does not pause automatic compaction.

**Behavior:**

1. Acquires the compact lock — only one compaction per process at a time
2. Takes a snapshot of all messages
3. Calls LLM with a structured 9-section summarization prompt
4. Checks the summary; a truncated, refused or empty summary counts as a failure and the history stays unchanged
5. Replaces the history with a `[compact_boundary]` marker message and the summary
6. Restores post-compact context: recently-read files (up to 5; 5K tokens each, 50K in total), active skills (5K each, 25K in total), and the current plan

**Configuration:**

| Field | Type | Default | Description |
|------|------|--------|------|
| `CompactThreshold` | `float64` | `80.0` | Token usage % to trigger automatic compaction |
| `CompactTimeout` | `duration` | derived | Timeout for the compact LLM call. Priority: spawn option > `agent.yaml` `compact_timeout` > provider `timeout_sec` × 4 (driver default 5 min → 20 min) > `30s` floor |

Above 70% usage (based on the provider-reported prompt tokens), a hint to save context is added to the system prompt. This value is fixed.

**Feature Flag:** automatic compaction can be turned off with the `compaction` flag of the [feature profile](/guide/configuration#feature-profiles). It is on in every profile except `baseline`.

---

### 1.4 File System (FileSystem)

#### Open

Opens a VFS device path and returns a file descriptor.

```
Signature: Open(pid PID, path string, flags OpenFlag) (FD, error)
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `pid` | `PID` | Process ID |
| `path` | `string` | VFS path (e.g., `/dev/llm/claude`) |
| `flags` | `OpenFlag` | `O_RDONLY(0)`, `O_WRONLY(1)`, `O_RDWR(2)` |

**Return Value:** `(FD, error)` — FD starts from 3 and increments

**Path Matching Rules:**

1. **Exact match** — path matches exactly (e.g., `/dev/shell`)
2. **Longest prefix match** — selects the longest prefix, remaining part is passed as subpath to the device factory
   - Example: `/dev/fs/path/to/file` -> matches `/dev/fs`, subpath = `/path/to/file`

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | Device does not exist |
| `DRIVER` | The driver failed to open the path. A driver may return a more specific code, such as `PERMISSION` or `NOT_FOUND` |

**Example:**

```go
fd, err := v.Open(pid, "/dev/llm/claude", vfs.O_RDWR)
```

---

#### Read

Reads data from a file descriptor.

```
Signature: Read(pid PID, fd FD, length int) ([]byte, error)
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `pid` | `PID` | Process ID |
| `fd` | `FD` | File descriptor |
| `length` | `int` | Maximum number of bytes to read |

**Return Value:** `([]byte, error)`

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | FD is invalid (process has no FDTable or FD does not exist) |
| `DRIVER` | Driver read failed; a driver may return a more specific code |

**Example:**

```go
data, err := v.Read(pid, fd, 65536)
```

---

#### Write

Writes data to a file descriptor.

```
Signature: Write(ctx context.Context, pid PID, fd FD, data []byte) error
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `ctx` | `context.Context` | Supports cancellation (Kill signal interrupts LLM calls) |
| `pid` | `PID` | Process ID |
| `fd` | `FD` | File descriptor |
| `data` | `[]byte` | Data to write |

**Return Value:** `error`

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | FD is invalid |
| `DRIVER` | Driver write failed; a driver may return a more specific code, such as `TIMEOUT` or `RATE_LIMIT` |

> `Write` accepts a `context.Context` parameter to support interrupting in-progress LLM calls during Kill. This is the only VFS operation that requires a `ctx` parameter.

**Example:**

```go
err := v.Write(ctx, pid, fd, []byte(`{"intent":"Analyze code"}`))
```

---

#### Close

Closes a file descriptor.

```
Signature: Close(pid PID, fd FD) error
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `pid` | `PID` | Process ID |
| `fd` | `FD` | File descriptor |

**Return Value:** `error`

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | FD is invalid |
| `DRIVER` | Driver close failed |

**Behavior:** Calls the device's `Close()` method and atomically removes the FD from the FDTable.

**Example:**

```go
err := v.Close(pid, fd)
```

---

#### Stat

Queries path metadata.

```
Signature: Stat(path string) (FileStat, error)
```

**Parameters:**

| Parameter | Type | Description |
|------|------|------|
| `path` | `string` | VFS path |

**Return Value:** `(FileStat, error)`

**FileStat Structure:**

| Field | Type | Description |
|------|------|------|
| `Name` | `string` | Path name |
| `Size` | `int64` | File size |
| `IsDevice` | `bool` | Whether it is a device |
| `DevicePath` | `string` | Matched device registration path |

**Error Codes:**

| Error Code | Trigger Condition |
|--------|---------|
| `NOT_FOUND` | Device does not exist |
| `DRIVER` | Metadata retrieval failed |

**Example:**

```go
stat, err := v.Stat("/dev/llm/claude")
```

---

### 1.5 Debugging (Debugger)

#### SyscallEvent Automatic Recording

Calls made by a process are recorded as `SyscallEvent`. They are written to `events.jsonl` in the process's data directory and delivered through the process's `DebugChan` (buffer size 256) for live tracing.

**Event Creation:**

```go
event := debug.NewEvent(pid, createdAt, syscall, args)
```

**Event Completion:**

```go
debug.CompleteEvent(&event, result, err, duration)
```

**SyscallEvent Structure:**

| Field | Type | Description |
|------|------|------|
| `Timestamp` | `time.Duration` | Offset relative to process creation time |
| `PID` | `PID` | Process ID |
| `Syscall` | `string` | Matches the interface method name (`"Spawn"`, `"Open"`, `"CtxWrite"`, etc.) |
| `Args` | `map[string]any` | Call parameter snapshot |
| `Result` | `any` | Return value |
| `Err` | `error` | Error information |
| `Duration` | `time.Duration` | Execution duration |
| `TraceID` / `SpanID` | `string` | Distributed tracing identifiers |

**Delivery Mechanism:**

- Written non-blockingly to `DebugChan` via `debug.EmitEvent(ch, event)`
- When the buffer is full, the oldest event is dropped; the call itself never blocks
- Skipped when `DebugChan` is `nil` (zero overhead)
- Before closing, `proc.DebugChan` is set to `nil` first (under lock) to prevent concurrent writes

**Consumption:** Streamed through the IPC `attach_debug` method (see [IPC Architecture](/reference/ipc)); this is what `rnix strace` uses.

---

### 1.6 IPC Management (IPCManager)

#### Send

Send a message to the target process.

```
Signature: Send(senderPID PID, targetPID PID, data []byte) error
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `senderPID` | `PID` | Sender process ID |
| `targetPID` | `PID` | Target process ID |
| `data` | `[]byte` | Message data |

**Error Codes:** `NOT_FOUND` (the sender or target does not exist, or the target has ended)

#### Recv

Block to receive a message.

```
Signature: Recv(pid PID) (*Message, error)
```

Blocks until a message arrives. If the queue is closed or the process is cancelled while waiting, it returns `TIMEOUT`.

#### Pipe

Create an inter-process pipe.

```
Signature: Pipe(writerPID PID, readerPID PID) (writeFD FD, readFD FD, error)
```

Returns two file descriptors: the writer end and the reader end. The pipe buffers up to 64 KiB. After the writer closes, the reader gets the remaining data and then end-of-file; writing after the reader closes returns `BROKEN_PIPE`.

### 1.7 Signal Management (SignalManager)

#### Signal

Deliver a signal to the target process.

```
Signature: Signal(pid PID, sig Signal) error
```

5 signals:

| Signal | Value | Blockable | Custom Handler | Default Behavior |
|--------|-------|-----------|----------------|------------------|
| `SIGTERM` | `1` | Yes | Yes | End the process, with a grace period |
| `SIGKILL` | `2` | No | No | End the process immediately |
| `SIGINT` | `3` | Yes | Yes | End the process immediately |
| `SIGPAUSE` | `4` | Yes | Yes | Suspend the process and its descendants |
| `SIGRESUME` | `5` | Yes | Yes | Resume the process and its suspended descendants |

Unlike `Kill`, `Signal` returns `NOT_FOUND` for a process that has already ended.

#### SignalTree

```
Signature: SignalTree(pid PID, sig Signal) (int, error)
```

Delivers a signal to a process and all its descendants, and returns the number of processes reached.

#### SigBlock / SigUnblock

```
Signature: SigBlock(pid PID, sig Signal) error
Signature: SigUnblock(pid PID, sig Signal) error
```

A blocked signal is kept as pending and delivered when it is unblocked. Blocking `SIGKILL` returns `INVALID`.

#### SuspendSubtree / ResumeSubtree

```
Signature: SuspendSubtree(root PID) (int, error)
Signature: ResumeSubtree(root PID) (affected int, skipped int, err error)
```

Suspend or resume a process and its descendants. Neither affects the parent of `root`. See [Process Resume](/guide/process-resume).

### 1.8 Mount Management (MountManager)

```
Signature: Mount(path string, config MCPConfig) error
Signature: Unmount(path string) error
Signature: ListMounts() []MCPMount
```

MCP servers are mounted to `/mnt/mcp/{pid}-{serverName}` paths; any other path returns `INVALID`, and a server that cannot be started returns `DRIVER`. A process's mounts are released when it ends, and all remaining mounts when the daemon stops.

### 1.9 Three-Level Concurrency Model

A process can run threads and coroutines. The parent process must be running, otherwise these calls return `INVALID`.

#### SpawnThread

```
Signature: SpawnThread(parentPID PID, intent string) (TID, error)
Signature: JoinThread(parentPID PID, tid TID) error
```

A thread shares the parent process's context and runs in its own goroutine. It is cancelled when the parent process is cancelled.

#### SpawnCoroutine

```
Signature: SpawnCoroutine(parentPID PID, fn CoroutineFunc) (CoID, error)
Signature: Yield(parentPID PID, coID CoID, value any) error
Signature: ResumeCoroutine(parentPID PID, coID CoID) (any, error)
```

`CoroutineFunc` is `func(yield func(any)) any`. Coroutines are scheduled cooperatively: each `ResumeCoroutine` runs the function to its next `yield` and returns the yielded value.

### 1.10 Supervisor Management

```
Signature: SpawnSupervisor(spec SupervisorSpec) (PID, error)
```

Creates a supervisor and starts its children. Strategies: `one_for_one` (default), `one_for_all`, `rest_for_one`. By default a supervisor allows 3 restarts within 60 seconds. A spec without children or with an unknown strategy returns `INVALID`. See [Monitoring & Supervisor](/guide/monitoring).

---
