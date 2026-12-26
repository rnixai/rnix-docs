# Rnix Architecture

This document is intended for contributors who want to deeply understand Rnix's internal design. It is recommended to first familiarize yourself with [Core Concepts](/guide/concepts) before reading — concept definitions are not repeated here; instead, the focus is on **design decisions, interface boundaries, data flow, and extension paths**.

> For specific API signatures and parameter details, see the [Reference Manual](/reference/).
> For hands-on operational guides, see the [Tutorials](/tutorials/).

---

## Table of Contents

1. [Microkernel Design](#_1-microkernel-design)
2. [Process Model](#_2-process-model)
3. [Driver Layer](#_3-driver-layer)
4. [Context Management](#_4-context-management)
5. [Step Recording System](#_5-step-recording-system)

---

## 1. Microkernel Design

### 1.1 Design Philosophy

The Rnix kernel uses an **interface composition pattern** — system calls are classified by function into independent sub-interfaces, and a unified `KernelImpl` struct composes their implementations. This design choice emerges from the intersection of the OS metaphor and Go language characteristics:

- **Unix microkernel metaphor**: Traditional microkernels separate process management, filesystem, and IPC into independent servers. Rnix simulates this separation within a single process using interface boundaries, with each sub-interface taking responsibility for a single functional domain.
- **Natural fit with Go interface composition**: Go's philosophy of small interfaces + composition over large interfaces is a perfect match — each sub-interface defines only a few methods, with clear responsibilities, independently testable and evolvable.

Design record: Interface composition vs single large interface vs function collection — the core reason for choosing interface composition is **extensibility**: adding a new category of syscalls only requires defining a new interface and implementing it on `KernelImpl`, without affecting compilation or testing of existing sub-interfaces.

### 1.2 KernelImpl and Sub-Interfaces

`KernelImpl` is the kernel's core implementation struct, defined in `kernel/kernel.go`. Its central fields are (excerpt):

```go
type KernelImpl struct {
    procTable *xsync.SyncMap[types.PID, *Process]
    vfs       *vfs.VFS
    ctxMgr    *rnixctx.Manager
    callbacks KernelCallbacks

    reapCh       chan types.PID
    stopCh       chan struct{}
    reaperWg     sync.WaitGroup
    shutdownOnce sync.Once

    mountMgr MountManager
    // ...
}
```

It implements these classified sub-interfaces through its method set (except for `MountManager`, which is held as a field):

| Sub-Interface | Methods | Responsibility |
|---------------|---------|----------------|
| **ProcessManager** | `Spawn(intent, agent, opts) (PID, error)` | Process creation (allocate PID, context, FD, start reasoning goroutine) |
|  | `Kill(pid, signal) error` | Send signal to process |
|  | `Wait(pid) (ExitStatus, error)` | Block until process ends and trigger reapProcess resource release |
| **SubtreeManager** | `SuspendSubtree(pid) (int, error)` | Suspend a process and all its running descendants |
|  | `ResumeSubtree(pid) (affected, skipped int, err error)` | Continue a process and its suspended descendants |
| **SignalManager** | `Signal(pid, sig) error` | Deliver signal |
|  | `SigBlock(pid, sig) error` / `SigUnblock(pid, sig) error` | Block and unblock a signal; kernel-internal, no command or tool uses them |
| **SupervisorManager** | `SpawnSupervisor(spec) (PID, error)` | Create a supervisor tree, used for the `supervisors` in `init.yaml` |
| **MountManager** | `Mount(path, config) error` | Mount MCP server to `/mnt/mcp/` |
|  | `Acquire(path) error` | Add an owner to an existing mount |
|  | `Unmount(path) error` | Release one owner; the last one closes the connection |
|  | `UnmountAll() error` | Unmount all MCP (called during Shutdown) |
|  | `ListMounts() []MCPMount` | List current mounts |

Compile-time interface compliance check ensures `KernelImpl` satisfies the `ProcessManager` constraint:

```go
var _ ProcessManager = (*KernelImpl)(nil)
```

### 1.3 KernelCallbacks Mechanism

`KernelCallbacks` is the notification channel from kernel to CLI/UI layer, decoupling kernel from presentation logic:

```go
type KernelCallbacks interface {
    OnSpawn(pid types.PID, intent, provider, model, uuid string)
    OnStep(pid types.PID, step int, total int)
    OnStepComplete(pid types.PID, step int, action string, summary string, hasError bool, durationMs float64)
    OnComplete(pid types.PID, result string, exit ExitStatus)
    OnError(pid types.PID, err error)
    OnAskUser(pid types.PID, requestID string, questions []byte) ([]byte, error)
    OnStemDiff(pid types.PID, matches []StemMatchResult, selected []string, fromMemory bool)
    OnThinking(pid types.PID, step int, text string)
}
```

| Callback | Trigger | Purpose |
|----------|---------|---------|
| OnSpawn | After process registered in process table | CLI displays `[kernel] spawning PID N (uuid: …, provider/model)...` |
| OnStep | At start of each reasonStep loop | CLI displays `[agent/N] reasoning step X...` (only with `--verbose`) |
| OnStepComplete | After a step finishes | CLI displays `[agent/N] step X: summary` |
| OnThinking | While the LLM is thinking | CLI shows a thinking indicator |
| OnStemDiff | When the default agent picks Skills | CLI displays the selected Skills |
| OnAskUser | When the agent asks a question | CLI prompts the user and returns the answer |
| OnComplete | After the process finishes | CLI displays final result and exit code |
| OnError | When the process finishes with an error | CLI displays error message |

Passing `nil` disables callbacks (silent mode), suitable for testing and embedded integration.

### 1.4 Data Flow: From Spawn to Completion

A complete agent execution follows this data flow:

```
CLI Layer                Kernel Layer              VFS/Driver Layer
  │                        │                         │
  │  Spawn(intent, agent)  │                         │
  ├───────────────────────>│                         │
  │                        │  CtxAlloc(0)            │
  │                        ├────────────────────────>│ context.Manager
  │                        │                         │
  │                        │  Set prompt sections    │
  │                        ├────────────────────────>│ context.Manager
  │                        │                         │
  │                        │  Open(/dev/llm/...)     │
  │                        ├────────────────────────>│ vfs.DeviceRegistry
  │                        │                         │
  │                        │  [Start reasoning goroutine]
  │                        │                         │
  │     OnSpawn(pid, provider, model) │                         │
  │<───────────────────────│                         │
  │                        │                         │
  │                     ┌──┤ reasonStep loop         │
  │     OnStep(step 1)  │  │                         │
  │<────────────────────┤  │  BuildPrompt(cid)       │
  │                     │  ├────────────────────────>│ context.Manager
  │                     │  │                         │
  │                     │  │  Write(llmFD, req)      │
  │                     │  ├────────────────────────>│ /dev/llm/...
  │                     │  │                         │
  │                     │  │  Read(llmFD)            │
  │                     │  ├────────────────────────>│ /dev/llm/...
  │                     │  │                         │
  │                     │  │  [Read tool calls]      │
  │                     │  │                         │
  │                     │  │  For each tool call:    │
  │                     │  │  Open/Write/Read/Close   │
  │                     │  ├────────────────────────>│ /dev/fs, /dev/shell, ...
  │                     │  │                         │
  │                     │  │  AppendToolResult(cid)   │
  │                     │  ├────────────────────────>│ context.Manager
  │                     │  │                         │
  │                     └──┤ No tool calls → done    │
  │                        │                         │
  │                        │  finishProcess(exit)     │
  │   OnComplete(result)   │                         │
  │<───────────────────────│                         │
  │                        │                         │
  │  Reap (IPC server)     │                         │
  ├───────────────────────>│  reapProcess sequence   │
  │                        ├────────────────────────>│ CtxFree, CloseAll, ...
```

### 1.5 Extension Paths

**Adding a new syscall:**

1. Define a new interface in `kernel/` (e.g., `type FooManager interface { ... }`)
2. Implement methods on `KernelImpl`
3. Add compile-time check: `var _ FooManager = (*KernelImpl)(nil)`
4. Emit an event with `emitEvent` so that strace shows the call
5. Add an IPC method (`ipc/protocol.go`) so CLI can invoke it

**Adding a new device driver:**

1. Implement a `vfs.VFSFileFactory` function
2. If agents should use the device through tools, implement `ToolDescriptor` on the driver
3. Call `devReg.RegisterWithDriver(path, factory, driver)` in the initialization code in `cmd/rnix/main.go`
4. VFS automatically handles Open/Read/Write/Close routing

---

## 2. Process Model

### 2.1 Process Struct Design

`Process` is defined in `kernel/process.go` and is the complete runtime representation of a Rnix process. The most important fields, grouped by function:

**Identity and State (immutable / mu-protected):**

| Field | Type | Description |
|-------|------|-------------|
| PID | `types.PID` | Globally unique, immutable after creation |
| UUID | `string` | UUID v7 — globally unique across daemon restarts, time-ordered |
| PPID | `types.PID` | Parent process PID, modifiable when orphan is reparented |
| State | `types.ProcessState` | Current state machine state, mu-protected |
| Intent | `string` | Intent description at creation, immutable |
| Skills | `[]string` | List of loaded skill names |
| Children | `[]types.PID` | Child process PID list |
| CreatedAt | `time.Time` | Process creation time (used for elapsed and strace timestamps) |
| Exit | `*ExitStatus` | Set when the process ends or is suspended, records exit status |

**Resources and Channels:**

| Field | Type | Description |
|-------|------|-------------|
| FDTable | `map[types.FD]vfs.VFSFile` | File descriptor table (VFS manages actual state internally) |
| DebugChan | `chan types.SyscallEvent` | Buffer 256, strace trace channel |
| LogChan | `chan types.LogEntry` | Buffer 256, reasoning log channel |
| Done | `chan ExitStatus` | Buffer 1, process exit signal |
| CtxID | `types.CtxID` | Associated context space ID |

**Reasoning State:**

| Field | Type | Description |
|-------|------|-------------|
| Result | `string` | Final reasoning output |
| TokensUsed | `int` | Cumulative token consumption |
| ContextBudget | `int` | Largest prompt a single step may send, in tokens (0 = unlimited) |
| MaxTokens / MaxCost | `int64` / `float64` | Budget for the whole process (0 = unlimited) |
| AllowedTools / AllowedDevices | `[]string` | Tool and device whitelists (empty = all allowed) |
| MCPMounts | `[]string` | Auto-mounted MCP paths |

**Suspension (mu-protected):**

| Field | Type | Description |
|-------|------|-------------|
| SuspendReason | `string` | Why the process is suspended; empty while running |
| pausedAt | `time.Time` | When the current suspension started; zero if not suspended |

**Synchronization Primitives:**

| Field | Type | Description |
|-------|------|-------------|
| mu | `sync.Mutex` | Protects all mutable state |
| cancel | `context.CancelFunc` | Cancels reasoning goroutine |
| ctx | `context.Context` | Reasoning goroutine's context |
| wg | `sync.WaitGroup` | Waits for reasoning goroutine completion |
| reapOnce | `sync.Once` | Ensures reapProcess executes only once |

### 2.2 State Machine

Process states follow a fixed set of transitions. Apart from Running ⇄ Suspended, there is no way back:

```
Created ──Start()──→ Running ──Terminate()──→ Zombie ──Reap()──→ Dead
                      │   ▲                                       ▲
              suspend ▼   │ resume                                │
                     Suspended ───────────── kill ────────────────┘
```

| Transition | Method | Trigger |
|------------|--------|---------|
| Created → Running | `Start()` | Reasoning goroutine launches |
| Running → Zombie | `Terminate(exit)` | Reasoning complete/error/timeout/Kill |
| Running → Suspended | `suspendProcess` | User pause, a limit is reached (budget, context, provider quota, loop), or daemon shutdown |
| Suspended → Running | `ResumeSubtree` / resume | Continues in the same process |
| Suspended → Dead | Kill | No goroutine is left to wait for, so the Zombie state is skipped |
| Zombie → Dead | `Reap()` | End of the spawn stream, a Wait call, or auto-reaper cleanup |

State transition logic uses a `validTransitions` table-driven approach:

```go
var validTransitions = map[types.ProcessState][]types.ProcessState{
    types.StateCreated:   {types.StateRunning},
    types.StateRunning:   {types.StateZombie, types.StateSuspended},
    types.StateZombie:    {types.StateDead},
    types.StateSuspended: {types.StateRunning, types.StateDead},
}
```

Illegal transitions return `*SyscallError` (`ErrInternal`). `transitionLocked` checks transition legality while holding mu, ensuring concurrency safety.

### 2.3 PID Allocation Strategy

PIDs use a package-level `atomic.Uint64` for globally incrementing allocation:

```go
var pidCounter atomic.Uint64

func nextPID() types.PID {
    return types.PID(pidCounter.Add(1))
}
```

Design decisions:

- **No recycling**: PIDs increase monotonically, never reused. This simplifies process reference lifecycle management — references holding old PIDs won't accidentally point to new processes.
- **Starting from 1**: PID 0 is reserved for the "kernel/init" virtual process; top-level processes spawned directly by CLI have PPID 0. After a restart the daemon continues from the highest recorded PID.
- **Atomic operations**: No locking needed; multiple concurrent Spawns are safe.

### 2.4 Goroutine Lifecycle Management

Each process has a **dedicated reasoning goroutine**, launched during Spawn:

```go
proc.wg.Go(func() {
    defer k.recoverProcessPanic(proc)
    defer func() { _ = k.vfs.CloseAll(proc.PID) }()
    _ = proc.Start()    // Created → Running
    // ...
    k.reasonStep(proc, llmFD, opts)
})
```

Key constraints:

1. **wg tracking**: `wg.Go` tracks the goroutine; `wg.Wait()` in reapProcess waits for its exit.
2. **context.Cancel cancellation**: Kill calls `proc.Cancel()`, which also aborts the LLM request in flight. SIGTERM additionally starts a grace period (10 seconds by default) after which the kernel escalates to SIGKILL.
3. **defer CloseAll**: All open VFS file descriptors are closed before goroutine exit.
4. **Pause and resume**: SIGPAUSE cancels the context as well, waits for the goroutine to exit, saves a checkpoint and moves the process to Suspended. Resuming opens the LLM device again and starts a new goroutine that continues with the step after the last completed one. Suspended time is not counted as elapsed time, and the heartbeat monitor only looks at Running processes.

### 2.5 Resource Release Order

`reapProcess` (defined in `kernel/reap.go`) executes a strict resource release sequence. Idempotency is ensured via `reapOnce` — Wait and the auto-reaper may call concurrently, but only the first one executes:

| Step | Operation | Purpose |
|------|-----------|---------|
| 1 | `handleOrphanChildren(proc)` | Reparent running and suspended children to PID 0, push zombie children to reapCh |
| 2 | `proc.Cancel()` | Cancel context, notify reasoning goroutine to stop |
| 3 | `proc.wg.Wait()` | Wait for reasoning goroutine exit (its defer calls CloseAll) |
| 4 | Close the step, event and raw writers | Finish the files on disk, including `process-meta.json` |
| 5 | `close(DebugChan)`, `close(LogChan)` | Nil-ify first then close, preventing race with emitEvent |
| 6 | Clear remaining kernel state | Signal state and other per-process structures |
| 7 | `CtxFree(CtxID)` | Save `ctx-profile.json`, then free context space |
| 8 | `proc.Reap()` | Zombie → Dead state transition |
| 9 | Save `proc-info.json` | Final process information |

Step order is critical: orphan children must be handled first (step 1), then stop the goroutine (steps 2-3), then close files and channels (steps 4-5), and finally release resources (steps 6-9).

MCP mounts are released earlier, when the process finishes. The Dead process stays in the process table for 60 seconds before it moves to the history. A Zombie that nobody waits for is reaped automatically.

### 2.6 Concurrency Model

The unit of concurrency is the **process**: each one has its own goroutine, PID, context space and FD table. Agents work in parallel by spawning child processes, up to 4 levels deep. Children share no memory; a child returns its result to its parent when it finishes.

See [IPC & Concurrency](/guide/ipc-and-concurrency) for the ways processes work together.

### 2.7 Signal System

Rnix has 5 signals:

| Signal | Behavior |
|--------|----------|
| SIGTERM | Cancel the context; after the grace period escalate to SIGKILL |
| SIGKILL | Cancel the context |
| SIGINT | Cancel the context |
| SIGPAUSE | Suspend the process and its running descendants |
| SIGRESUME | Continue the process and its suspended descendants |

A termination signal sent to a Suspended process moves it directly to Dead.

---

## 3. Driver Layer

### 3.1 VFS Device Registration Mechanism

VFS (Virtual File System) is Rnix's resource abstraction layer. All external resources — LLM, filesystem, shell, MCP tools — are uniformly represented as "files" that can be Open/Read/Write/Closed.

**Core Abstraction (`vfs/vfs.go`):**

```go
type VFSFile interface {
    Read(length int) ([]byte, error)
    Write(ctx context.Context, data []byte) error
    Close() error
    Stat() (FileStat, error)
}

type VFSFileFactory func(subpath string, flags OpenFlag, workDir string) (VFSFile, error)
```

**Device Registry (`vfs/dev.go`):**

`DeviceRegistry` manages path-to-factory mappings, and remembers each driver so that its tools can be discovered:

```go
type DeviceRegistry struct {
    registry  *xsync.Registry[VFSFileFactory]
    driverMap *xsync.SyncMap[string, any]
}
```

- `Register(path, factory)` / `RegisterWithDriver(path, factory, driver)`: Register device (path must be unique; duplicate registration returns error)
- `Unregister(path)`: Unregister device (used during MCP Unmount)
- `Open(path, flags, workDir)`: Exact match first, then longest prefix match (`/dev/fs/src/main.go` matches `/dev/fs`)

**Path Resolution Strategy:**

1. Exact match: `Open("/dev/fs", ...)` → factory("", flags, workDir)
2. Longest prefix match: `Open("/dev/fs/src/main.go", ...)` → factory("/src/main.go", flags, workDir)

This allows device drivers to handle subpaths — for example, the `/dev/fs` driver resolves the subpath against the process's working directory.

**FD Table:**

Each process has an independent FD table (`fdTable`) in the VFS layer, with FDs allocated starting from 3 (0/1/2 reserved for semantic alignment with stdin/stdout/stderr). The FD table is managed by VFS, not directly held by the Process struct — Process.FDTable is only used to track whether an FD exists.

### 3.2 Registered Devices

The following devices are registered at system startup in `cmd/rnix/main.go`:

| Device Path | Driver Package | Description |
|-------------|---------------|-------------|
| `/dev/llm/{provider}` | `drivers/llm` | LLM calls, one device per provider in `providers.yaml` |
| `/dev/fs` | `drivers/fs` | Read, write, edit and search host files |
| `/dev/shell` | `drivers/shell` | Shell command execution |
| `/dev/web` | `drivers/web` | Web fetch and search |
| `/dev/lsp` | `drivers/lsp` | Language server queries |
| `/dev/tasks` | `drivers/tasks` | Task list |
| `/dev/memory/commit`, `/profile`, `/recall` | `drivers/memory` | Long-term memory |
| `/dev/skills/manage` | `drivers/skills` | Skill management |
| `/dev/intent` | `drivers/intent` | Intent orchestration |
| `/dev/tty` | `drivers/tty` | Ask the user a question |
| `/dev/cron` | `drivers/cron` | Scheduled jobs |
| `/proc` | `vfs.ProcFS` | Dynamic process info (`/proc/{pid}/status`, `intent`, `context`), read-only |

In addition, MCP servers are mounted at `/mnt/mcp/{pid}-{server}` during Spawn.

### 3.3 LLMDriver Interface

LLMDriver is defined in `drivers/llm/driver.go` and abstracts LLM capabilities:

```go
type LLMDriver interface {
    Call(ctx context.Context, req LLMRequest) (*LLMResponse, error)
    Stream(ctx context.Context, req LLMRequest) (<-chan StreamEvent, error)
    Info() DriverInfo
}
```

**LLMRequest (main fields):**

| Field | Type | Description |
|-------|------|-------------|
| Intent | `string` | User intent |
| SystemPrompt | `string` | System prompt |
| Messages | `[]Message` | Conversation history |
| Tools | `[]ToolDef` | Tools the model may call |
| Model | `string` | Model identifier (empty = driver default) |
| ReasoningEffort | `string` | Reasoning effort, passed through unchanged (empty = driver default) |
| MaxTurns | `int` | Maximum interaction turns |
| TimeoutMs | `int64` | Timeout in milliseconds |

**LLMResponse (main fields):**

| Field | Type | Description |
|-------|------|-------------|
| Content | `string` | LLM output content |
| ToolCalls | `[]ToolCall` | Tools the model wants to call |
| StopReason | `string` | Why the model stopped |
| TokensUsed | `int` | Tokens consumed in this call |
| InputTokens / OutputTokens / CachedInputTokens | `int` | Breakdown, where the provider reports it |

The `driver` field of a provider in `providers.yaml` selects the implementation:

| Type | `driver` values |
|------|-----------------|
| API | `openai` (and compatible endpoints), `openai-responses`, `anthropic`, `gemini` |
| CLI | `claude-cli`, `cursor-cli`, `codex-cli`, `qwen-cli` |

CLI drivers start the external program, which runs its own agent loop with its own tools.

Adding a new LLM driver only requires implementing the `LLMDriver` interface and creating it in `drivers/llm/factory.go`. Spawn chooses the device path in this order: `--provider`, `models.provider` in agent.yaml, the configured `default_provider`. reasonStep interacts with the LLM through VFS Read/Write, without directly depending on specific driver implementations. See [LLM Providers](/guide/llm-providers).

### 3.4 MCP Mount Mechanism

MCP (Model Context Protocol) integration is implemented through dynamic mounting, exposing MCP tools as VFS paths to agents.

**MCPTransport Interface (`vfs/mcp.go`):**

```go
type MCPTransport interface {
    Connect(ctx context.Context) error
    Call(ctx context.Context, method string, params json.RawMessage) (json.RawMessage, error)
    Close() error
    Ping(ctx context.Context) error
    // plus status methods: Status, Alive, ToolCount, ResourceCount, ...
}

type TransportFactory func(config MCPConfig) (MCPTransport, error)
```

The interface is defined in the `vfs` package (not `drivers/mcp`) — this is a **dependency inversion** design: vfs defines the interface, drivers/mcp provides the implementation, avoiding a reverse dependency from vfs → drivers.

**MountManager (interface defined in `kernel/kernel.go`, implemented in `vfs/mount.go`'s `vfs.MountManager` struct):**

Mount flow:
1. `TransportFactory(config)` → create transport
2. `transport.Connect(ctx)` → establish connection (5s timeout by default, configurable per server)
3. `mcpFileFactory(transport)` → create VFSFileFactory
4. `devReg.RegisterWithDriver(path, factory, mount)` → register in device registry

Mounts are reference-counted: a resumed or forked process that uses the same path adds an owner with `Acquire`.

Unmount flow (when the last owner releases the mount):
1. Remove from mounts table
2. `devReg.Unregister(path)` → remove from device registry
3. `transport.Close()` → close connection

**VFS Subpath Mapping:**

Subpaths under the mount point map to MCP protocol operations:

| VFS Path | MCP Operation | Read Behavior | Write Behavior |
|----------|---------------|---------------|----------------|
| `/mnt/mcp/{mount}/` | — | Returns `["tools","resources"]` | — |
| `/mnt/mcp/{mount}/tools` | `tools/list` | Returns tool list | — |
| `/mnt/mcp/{mount}/tools/{name}` | `tools/call` | Returns the result of the call just written | Invokes tool call |
| `/mnt/mcp/{mount}/resources` | `resources/list` | Returns resource list | — |
| `/mnt/mcp/{mount}/resources/{uri}` | `resources/read` | Reads resource content | — |

### 3.5 Agent Auto-Mount Lifecycle

An agent's `agent.yaml` can declare MCP dependencies. These are handled automatically during Spawn:

1. **Mount**: Iterate `agent.MCPConfigs`, execute `Mount("/mnt/mcp/{pid}-{serverName}", config)` for each MCP server
2. **Whitelist injection**: Mount paths are automatically added to `proc.AllowedDevices`
3. **Failure rollback**: If any MCP mount fails, already-mounted paths are rolled back, context is freed, and an error is returned
4. **Auto-unmount**: `finishProcess` releases each mount when the process ends; unmount failures do not block process exit

---

## 4. Context Management

### 4.1 Context Struct

`Context` is defined in `context/context.go` and represents an independent conversation space:

```go
type Context struct {
    ID           types.CtxID
    SystemPrompt string
    Sections     *SectionRegistry // builds the system prompt when set
    Messages     []Message
    MaxSize      int              // message limit, 0 = unlimited
    TokenLimit   int              // token capacity used for compaction
    // ...
}

type Message struct {
    Role            Role             `json:"role"`
    Content         string           `json:"content"`
    ToolCallID      string           `json:"tool_call_id,omitempty"`
    IsError         bool             `json:"is_error,omitempty"`
    ToolCalls       []ToolCall       `json:"tool_calls,omitempty"`
    ReasoningBlocks []ReasoningBlock `json:"reasoning_blocks,omitempty"`
    Reasoning       string           `json:"reasoning,omitempty"`
}
```

Role enum: `system`, `user`, `assistant`, `tool`.

MaxSize limits the number of messages. It is unlimited by default; `ctx_size` in `agent.yaml` sets a limit. Capacity is managed by tokens instead: when the estimated usage reaches 80% of TokenLimit, the kernel compacts the conversation. TokenLimit is 9/10 of the model's `context_window` from `providers.yaml`, or 200,000 if that is not configured.

### 4.2 Manager Methods

`Manager` manages the complete context lifecycle, with methods in three categories:

**Allocation and Release:**

| Method | Signature | Description |
|--------|-----------|-------------|
| CtxAlloc | `(size int) (CtxID, error)` | Allocate context, size is the message limit (0 = unlimited) |
| CtxFree | `(cid CtxID) error` | Free context (during reapProcess) |

**Content Operations:**

| Method | Signature | Description |
|--------|-----------|-------------|
| SetSystemPrompt / SetSections | `(cid, ...) error` | Set the system prompt, as text or as sections |
| AppendMessage | `(cid, role, content) error` | Append conversation message |
| AppendAssistantWithToolCalls | `(cid, content, reasoning, blocks, toolCalls) error` | Append an LLM response that calls tools |
| AppendToolResult / AppendToolError | `(cid, toolCallID, content) error` | Append tool execution result or error |
| Compact | `(cid, opts) (*CompactResult, error)` | Replace older history with a summary |
| CtxWrite | `(cid, offset, data) error` | Low-level write (offset=0 append, >0 overwrite) |
| CtxRead | `(cid, offset, length) ([]byte, error)` | Low-level read (JSON serialized) |

**Query:**

| Method | Signature | Description |
|--------|-----------|-------------|
| BuildPrompt | `(cid) (*PromptResult, error)` | Assemble complete LLM prompt |
| GetContextSummary | `(ctxID) (string, error)` | Summary for `/proc/{pid}/context` |

### 4.3 Prompt Assembly Flow

`BuildPrompt` returns a `PromptResult` containing `SystemPrompt` and `Messages` fields. reasonStep assembles these into an LLM request:

1. **System prompt construction** (Spawn phase):
   - The prompt is built from named sections: general rules, agent instructions (`instructions.md`, preceded by the spawn request's own system prompt if there is one), `AGENTS.md`, memory, environment information, loaded Skills and others
   - Skill bodies are added when the request is sent; the Claude Code CLI receives them as files instead
   - **`AGENTS.md` injection** — Spawn reads the nearest `AGENTS.md` up to the project root and injects it **after the agent instructions and before memory**. Only `AGENTS.md` is recognized (it never falls back to `CLAUDE.md`); content over 64 KiB is truncated. The file is read once at spawn, which protects the prompt-cache hit rate. Disable per-agent with `project_doc: false` in `agent.yaml`. See [AGENTS.md injection](/guide/agents-and-skills). (`kernel/sections.go`, `internal/config/agentsmd.go`)

2. **Message history accumulation** (reasonStep loop):
   - Initial: AppendMessage(user, intent)
   - Each LLM response with tool calls: AppendAssistantWithToolCalls
   - Tool call results: AppendToolResult(toolCallID, result)

3. **Send to LLM**:
   - `BuildPrompt(cid)` → PromptResult (SystemPrompt + Messages snapshot)
   - Serialize the request together with model, tools and other settings
   - Write to LLM VFS device

### 4.4 Token Budget Management

Two kinds of budget prevent a process from over-consuming LLM resources:

| Budget | Limits | Configured with | When reached |
|--------|--------|-----------------|--------------|
| `context_budget` | Prompt size of a single step | `agent.yaml`, or a supervisor child in `init.yaml`; otherwise 9/10 of the model's `context_window` | The context is compacted once; if it is still too large, the process is suspended with `context_full` |
| `max_tokens` / `max_cost` | Total tokens / USD of the process | `agent.yaml`; `max_tokens` also in `compose.yaml` | The process is suspended with `budget_exhausted` |

A step that delivers the final answer is not cut off: exceeding a limit there only produces a warning. CLI providers report totals for a whole session, so `context_budget` does not apply to them.

A suspended process keeps its progress and can be continued with `rnix resume`.

Exit code conventions:
- **0** — Normal completion
- **1** — Error (LLM failure, timeout, killed, etc.)
- **2** — Suspended (e.g. `budget_exhausted`, `quota_exhausted`), or the maximum number of turns was reached
- **3** — Suspended because the context is full (`context_full`)

### 4.5 Context and Process Lifecycle Binding

Context lifecycle is strictly bound to its owning process:

| Process Event | Context Operation |
|---------------|-------------------|
| Spawn begins | `CtxAlloc(0)` allocates context |
| Spawn fails (MCP mount error, etc.) | `CtxFree(cid)` immediate release |
| reasonStep loop | Continuous append / BuildPrompt |
| Suspended | Context is kept, and also saved in the checkpoint |
| reapProcess | `CtxFree(cid)` final release |

---

## 5. Step Recording System

### 5.1 StepRecord

Each `reasonStep` iteration is recorded as a step record, capturing the complete execution data for debugging and analysis. Main JSON fields:

| Field | Description |
|-------|-------------|
| `step` | Sequential step counter |
| `timestamp` | Time since the process started |
| `messages` / `message_count` | LLM messages sent in this step |
| `raw_response` | LLM response |
| `action` | Action type (`tool_call`, `plan`, `spawn`, `complete`, `specialize`, `replan`, `text`, `error`, …) |
| `summary` | Step summary |
| `tool_path`, `tool_input`, `tool_result`, `tool_error` | Tool call data |
| `tool_calls` | All tool calls, if the step made any |
| `input_tokens`, `output_tokens`, `cached_input_tokens`, `reasoning_tokens` | Token usage |
| `stop_reason` | Why the model stopped |

### 5.2 StepWriter

`StepWriter` persists the records as NDJSON (one JSON object per line) to disk:

```
~/.local/share/rnix/projects/<project>/steps/<uuid>/steps.jsonl
```

Files of finished processes are compressed to `.zst` after a day by default.

The directory is keyed by process UUID, enabling cross-session access to historical step data even after the daemon restarts.

### 5.3 IPC Methods

Two IPC methods expose step data:

| Method | Type | Description |
|--------|------|-------------|
| `get_step_detail` | Request-Response | Retrieve a single step record by PID or UUID and step number |
| `list_steps` | Request-Response | List all step summaries for a process |

These methods power the Dashboard's history view and LLM conversation viewer.

---

## Further Reading

- [Core Concepts](/guide/concepts) — Build the Rnix mental model
- [Reference Manual](/reference/) — Precise API signatures and parameter details
- [Tutorials](/tutorials/) — Hands-on practical guides
  - [Writing Your First Skill](/tutorials/writing-first-skill)
  - [Debugging Your First Bug](/tutorials/debugging-first-bug)
  - [Composing Multi-Agent Workflows](/tutorials/composing-multi-agent-workflow)
