# Rnix Core Concepts

Rnix is an operating system designed for AI agents (Agent OS). It draws on the core design philosophy of Unix — processes, filesystems, system calls — to provide a unified runtime environment for AI agents. In Rnix, every agent execution is a process, every external resource (LLM, filesystem, shell) is a file, and every interaction with the kernel is a system call. This document helps you build the core mental model of Rnix.

---

## 1. Process

### Definition

A process is the first-class computing unit in Rnix. When you execute the `rnix -i "intent"` command, the Rnix kernel creates an agent process to fulfill your intent. Each process has its own independent PID, context space, file descriptor table, and debug channel.

Rnix uses a daemon architecture for process management: a single background daemon holds the sole kernel instance and process table, and all CLI commands communicate with the daemon over a Unix domain socket. The daemon starts automatically on first `rnix` invocation and exits automatically after 60 seconds of idle time. You can also check daemon status with `rnix daemon status` or manually stop it with `rnix daemon stop`. This design makes processes visible at the system level — a process started in terminal A can be viewed and operated on in terminal B via `rnix ps`/`rnix kill`/`rnix strace`, consistent with Unix process behavior.

### Unix Analogy

| Rnix Concept | Unix Equivalent | Description |
|-------------|----------------|-------------|
| Process | Unix process | Runtime instance of a single agent execution |
| PID | Process ID | Globally unique, incrementally assigned, never recycled |
| State machine | Process states | Created → Running → Zombie → Dead, plus Suspended |
| Spawn | fork + exec | Create and start a new process |
| Kill | kill(2) signal | Send termination signal (SIGTERM/SIGKILL) |
| Pause/Resume | SIGSTOP/SIGCONT | Suspend and continue a process (SIGPAUSE/SIGRESUME) |
| Wait | waitpid(2) | Wait for process to finish and reclaim resources |

### Process Lifecycle

A process transitions through the following state machine:

```
Created ──→ Running ──→ Zombie ──→ Dead
             │   ▲                  ▲
       pause │   │ resume           │
       limit ▼   │                  │
           Suspended ───── kill ────┘
```

```mermaid
stateDiagram-v2
    [*] --> Created: Spawn()
    Created --> Running: Start()
    Running --> Zombie: Terminate()
    Running --> Suspended: pause or limit reached
    Suspended --> Running: resume
    Suspended --> Dead: Kill
    Zombie --> Dead: Reap()
    Dead --> [*]

    note right of Running: Reasoning loop executing
    note right of Zombie: Awaiting Wait/Reap
```

**State descriptions:**

- **Created** — Process object allocated, but reasoning loop has not started
- **Running** — Reasoning loop is executing, agent is thinking and using tools
- **Suspended** — The process is paused, either by you (`rnix suspend`, `p` in the dashboard) or by the kernel when it reaches a limit (token budget, full context, provider quota, loop detection). The request in flight is cancelled, the elapsed timer freezes, and the state is saved to disk, so a suspended process survives daemon restarts. `rnix resume` continues it
- **Zombie** — Reasoning has ended (completed normally, errored, timed out, or killed), waiting to be reaped
- **Dead** — All resources released. The process stays in the process table for about a minute, then moves to the history. **Dead is a frozen state, not terminal** — process data stays on disk until GC cleanup, and any Dead/Zombie process can be revived via `rnix resume`.

Apart from Running ⇄ Suspended, state transitions are one-directional; rollback is not allowed (e.g., cannot go from Zombie back to Running). Resuming a Dead process is therefore not a state transition — it starts a new process seeded from historical data.

### Resume Philosophy

Rnix treats Dead as a frozen state rather than terminal. Process observation data remains on disk after exit:

```
~/.local/share/rnix/projects/<project>/steps/<uuid>/
├── steps.jsonl          # Reasoning steps (messages, responses, tool calls)
├── events.jsonl         # Syscall events
├── raw.jsonl            # Raw LLM requests/responses
├── ctx-profile.json     # Context heatmap snapshot
├── process-meta.json    # System prompt + tool definitions
├── proc-info.json       # Process metadata
└── checkpoint.json      # Periodic checkpoint (every 5 steps or 30s)
```

The base directory is `~/.local/share/rnix`; set `RNIX_DATA_DIR` or `XDG_DATA_HOME` to move it.

This enables:

- **`rnix resume <pid|uuid>`** — Continue a dead process with preserved UUID
- **`rnix resume --fork <pid|uuid>`** — Explore from a historical point with a new UUID
- **Daemon restarts** — Processes running when the daemon stops are suspended and continue under the next daemon; processes you paused stay suspended until you resume them

See [Process Resume](/guide/process-resume) for the full resume workflow.

### Example: Complete Process Lifecycle

```bash
$ rnix -i "Analyze code"
```

This command triggers the following lifecycle:

1. **Spawn** — Kernel creates process (PID 1), allocates context space, opens LLM device, state is Created
2. **Start** — Reasoning goroutine launches, process transitions to Running
3. **ReasonStep loop** — Agent converses with LLM, may invoke filesystem or shell tools
4. **Complete** — Agent produces final result, process transitions to Zombie, exit status written to Done channel
5. **Reap** — The daemon releases the resources, process transitions to Dead

CLI output example:

```
[kernel] spawning PID 1 (uuid: …3f9a21, deepseek/deepseek-flash)...
[agent/1] step 1: /dev/fs → package main  import "fmt"  func main() { ... }
[agent/1] step 2: Code analysis results...
══ Result ══════════════════════════════
  Code analysis results...
════════════════════════════════════════
[kernel] PID 1 exited(0) | deepseek/deepseek-flash | tokens: 1234 | elapsed: 6.2s
```

### Process Tree

Each process records its parent-child relationship through PPID (Parent Process ID):

- Processes spawned directly by CLI have PPID 0 (top-level processes)
- Child processes record the parent's PID as their PPID at spawn time
- When a parent process exits, its surviving children (running or suspended) are **reparented** to PID 0, rather than being terminated — consistent with Unix where orphan processes are adopted by the init process

### Key Process Properties

| Property | Description |
|----------|-------------|
| PID | Globally unique process identifier (monotonically increasing, never recycled) |
| UUID | UUID v7 identifier — globally unique across daemon restarts, provides time-ordered uniqueness |
| PPID | Parent process PID |
| Intent | User intent string, immutable after creation |
| State | Current state (Created/Running/Suspended/Zombie/Dead) |
| SuspendReason | Why the process is suspended (e.g. `user_paused`, `quota_exhausted`) |
| PausedAt | Timestamp when the current suspension started; zero when not suspended |
| Skills | List of skill names owned by the process |
| CtxID | Associated context space identifier |
| FDTable | Process's open file descriptor table |
| AllowedTools / AllowedDevices | Tool whitelist (from the agent and its Skills) and the devices behind those tools; empty = unrestricted |
| DebugChan | Debug event channel (buffer 256), consumed by strace |
| TokensUsed | Cumulative token consumption |
| Provider | Resolved LLM provider name (immutable after spawn) |
| Model | Resolved model name (immutable after spawn) |

### Process Identification: PID and UUID

Each process has two identifiers:

- **PID** — A monotonically increasing integer that is never recycled. After a restart the daemon continues counting from the recorded history. A resumed Dead process gets a new PID.
- **UUID** (UUID v7) — A globally unique identifier that persists across daemon restarts and is kept by `rnix resume`. UUID v7 embeds a timestamp, providing natural time-ordering. Step records and trace data are stored using UUID for cross-session continuity.

In most CLI commands, PID is used for referencing processes. The UUID is used for stored data, in Dashboard history views, and by `rnix resume`; `rnix ps --uuid` shows it.

### Process History & Persistence

A process's observation data is written to disk while it runs and completed when it exits:

- **proc-info.json**: Process metadata snapshot (PID, UUID, state, provider, model, tokens, timestamps)
- **steps.jsonl**: All reasoning steps with messages, responses and tool calls
- **raw.jsonl**: Raw LLM request/response bodies
- **events.jsonl**: Full syscall event trace for debugging
- **ctx-profile.json**: Context composition heatmap snapshot
- **process-meta.json**: System prompt and tool definitions used during execution
- **checkpoint.json**: Periodic checkpoint (every 5 steps / 30s) for fast resume

This persistence enables:

- **Dashboard history browsing** — view dead process details, timelines, and LLM conversations
- **Process resume** — revive any Dead/Zombie/Suspended process from its persisted data
- **Cross-session continuity** — UUID v7 identifies processes across daemon restarts
- **Garbage collection** — by default step data is kept permanently; `gc.retention_days` and `gc.max_entries` limit it. `raw.jsonl` is cleaned up separately (30 days or 10 GB in total by default)

The history is loaded on daemon startup. Running and Suspended processes are exempt from GC cleanup.

---

## 2. Virtual File System (VFS)

### Definition

VFS is Rnix's unified abstraction layer. All external resources — LLM inference engines, host filesystem, shell command execution, process runtime status — are accessed through unified file paths. Rnix follows the Unix "everything is a file" philosophy: you Open a device path to get a file descriptor (FD), interact with the device through Read/Write, and finally Close to release resources.

### Unix Analogy

| Rnix Concept | Unix Equivalent | Description |
|-------------|----------------|-------------|
| VFS | Virtual file system | Unified resource access abstraction layer |
| `/dev/` | Device files | LLM, filesystem, shell, and other devices |
| `/proc/` | procfs | Dynamically generated process runtime information |
| FD (File Descriptor) | File descriptor | Per-process incrementing integer, allocated from 3 (0/1/2 reserved) |
| DeviceRegistry | Device driver registration | Maps VFS paths to device factories |

### Device Path Table

The main VFS device paths in Rnix:

| VFS Path | Purpose | Tools |
|---------|---------|-------|
| `/dev/llm/<provider>` | LLM inference; one device per entry in `providers.yaml` (API providers or the Claude Code, Cursor, Codex and Qwen CLIs) | — |
| `/dev/fs` | Host filesystem access | Read, Write, Edit, Glob, Grep |
| `/dev/shell` | Shell command execution | Bash |
| `/dev/web` | Web access | WebFetch, WebSearch |
| `/dev/lsp` | Language server queries | LSP |
| `/dev/tasks` | Task list | TaskCreate, TaskUpdate, TaskList, TaskGet |
| `/dev/memory/commit`, `profile`, `recall` | Long-term memory | MemoryCommit, MemoryProfile, MemoryRecall |
| `/dev/skills/manage` | Skill management | SkillManage |
| `/dev/intent` | Intent orchestration | IntentDecompose, IntentStatus, IntentConfirm, IntentExecute |
| `/dev/tty` | Ask the user | AskUserQuestion |
| `/dev/cron` | Scheduled jobs | CronCreate, CronList, CronDelete |
| `/mnt/mcp/{pid}-{server}` | MCP servers, mounted per process | Tools of the server |
| `/proc/{pid}/status` | Process status (JSON) | — |
| `/proc/{pid}/intent` | Process intent (plain text) | — |
| `/proc/{pid}/context` | Process context summary | — |

### Example: VFS Operation Chain During Reasoning

When an agent reads a file during reasoning, the VFS operations are as follows (steps 1 and 7 happen once per process; steps 2-6 belong to a single reasoning step):

```
1. Open("/dev/llm/claude", O_RDWR)       → FD 3            Open LLM device
2. Write(3, <request JSON>)              → ok              Send inference request to LLM
3. Read(3, 1048576)                      → <response>      Read LLM response
4. Open("/dev/fs/src/main.go", O_RDONLY) → FD 4            Agent requests file read (tool call)
5. Read(4, 1048576)                      → <file content>  Get file content
6. Close(4)                              → ok              Close file device
7. Close(3)                              → ok              Close LLM device when the process ends
```

### DeviceRegistry: Device Discovery and Prefix Matching

The DeviceRegistry maps VFS paths to corresponding device drivers. It supports two matching modes:

1. **Exact match** — Path exactly matches registered path (e.g., `/dev/shell`)
2. **Longest prefix match** — Path starts with registered path (e.g., `/dev/fs/path/to/file` matches `/dev/fs`, with remaining `/path/to/file` passed as subpath to the driver)

All device drivers implement the unified `VFSFile` interface:

```
VFSFile Interface:
  Read(length)      — Read data from device
  Write(ctx, data)  — Write data to device (supports context cancellation)
  Close()           — Close device, release resources
  Stat()            — Get device metadata
```

Device registration is completed via dependency injection when the daemon starts — the daemon process initializes the kernel, VFS, and all drivers, registering them with the DeviceRegistry. CLI commands act as clients communicating with the daemon via IPC, never directly touching the kernel or devices.

---

## 3. Agent and Skill

### Agent: Who I Am

An Agent defines the identity and role of an intelligent agent. It answers the question "Who am I" — including name, description, model preferences, context budget, and which Skills it references.

An Agent's configuration is in `agent.yaml`, paired with `instructions.md` for role instructions. Agents are stored in `~/.config/rnix/agents/` (global) or `.rnix/agents/` (project):

```
agents/code-analyst/
├── agent.yaml        # Agent config (identity, model preferences, skill references)
└── instructions.md   # Agent role definition (system prompt)
```

Its `agent.yaml` looks like this (`models` is optional; without it the default provider is used, and `--provider` / `--model` override it):

```yaml
name: code-analyst
description: "Agent that analyzes code quality, identifies issues, and provides improvement suggestions"
models:
  provider: deepseek
  preferred: deepseek-flash
  fallback: deepseek-v4-pro
skills:
  - code-analysis
```

### Skill: How to Do X

A Skill defines a specific piece of procedural knowledge — it answers the question "How to do X". Skills follow the Agent Skills industry standard, represented as `SKILL.md` files containing YAML frontmatter (metadata + tool permissions) and a Markdown body (operational guide). Skills are stored in a four-path model (project/user × native/agents namespace), resolved by `ResolveSkillScopes(cwd)`:

| Path | Scope | Namespace | Priority |
|------|-------|-----------|----------|
| `<project>/.rnix/skills/` | project | native | 1 (highest) |
| `<project>/.agents/skills/` | project | agents | 2 |
| `~/.config/rnix/skills/` | user | native | 3 |
| `~/.agents/skills/` | user | agents | 4 (lowest) |

Resolution rules: `project > user` (cross-scope), `native > agents` (same-scope). The winning copy completely replaces all shadowed copies. See [Skill Packages](/guide/skill-packages) for the complete management model.

```
skills/code-analysis/
└── SKILL.md          # Skill definition (Agent Skills standard format)
```

Using `code-analysis` as an example, its `SKILL.md` frontmatter:

```yaml
name: code-analysis
description: >
  Analyze code quality, identify bugs, performance issues and security
  vulnerabilities.
allowed-tools: Read Write Edit Glob Grep Bash
```

The `allowed-tools` field lists the **semantic tool names** (PascalCase, the Claude Code canonical form) this Skill can use — this is the core of Rnix's permission model. VFS device paths such as `/dev/fs` are accepted too.

### Unix Analogy

| Rnix Concept | Unix Equivalent | Description |
|-------------|----------------|-------------|
| Agent | Executable program (/usr/bin/xxx) | Defines "who I am" — role, model preferences |
| Skill | Shared library (.so/.dylib) | Defines "how to do X" — procedural knowledge, tool permissions |
| Process | Runtime process instance | Runtime manifestation of Agent + Skill combination |

Just as a Unix executable links multiple shared libraries, an Agent can reference multiple Skills.

### Four-Layer Capability Model

```
┌──────────────────────────────────────┐
│      Process (Runtime Instance)      │
│  PID, State, FDTable, DebugChan...   │
├──────────────────────────────────────┤
│         Agent (Who I Am)             │
│  name, models, context_budget        │
│  instructions.md → System prompt     │
├──────────────────────────────────────┤
│     Skill A          Skill B         │
│  "How to analyze    "How to write    │
│   code"              tests"          │
│  allowed-tools:    allowed-tools:    │
│  Read Grep         Read              │
│  Bash              Write             │
├──────────────────────────────────────┤
│      VFS Device Layer (Capabilities) │
│  /dev/fs  /dev/shell  /dev/llm/...   │
└──────────────────────────────────────┘
```

Processing flow during Spawn:

1. CLI `--agent=code-analyst` → AgentLoader loads `agent.yaml` + `instructions.md`
2. AgentLoader parses `skills` list → SkillLoader loads each `SKILL.md`
3. `AllowedTools()` merges the agent's own `tools` with all Skills' `allowed-tools` → sets the process's tool whitelist, enforced per tool. An empty whitelist means no restriction; a child never gets more than its parent, and `--tools` narrows it further
4. Agent instructions, the nearest project `AGENTS.md` (after the instructions, before memory) and the Skill bodies → become part of the LLM system prompt

### Agent vs Skill Separation of Concerns

| Dimension | Agent | Skill |
|-----------|-------|-------|
| Definition | "Who I am" — identity and role | "How to do X" — procedural knowledge |
| Model preferences | Yes (provider/preferred/fallback) | No |
| Context budget | Yes (context_budget) | No |
| Tool permissions | Optional (tools) | Yes (allowed-tools) |
| Reusability | Specific role | Shared across Agents |

### Progressive Loading Strategy

By default all Skills in an agent's `skills` list are loaded in full at spawn. To save context, list rarely needed ones under `deferred_skills` instead:

1. **Discovery** — only the name and description go into the tool list
2. **Activation** — the model finds the Skill with `ToolSearch` and loads its full body with the `Skill` tool
3. **Execution** — scripts and resource files next to `SKILL.md` are read on demand

---

## 4. System Calls (Syscall)

### Definition

System calls (syscalls) are how work reaches the kernel. Just as Unix processes request kernel services like file I/O and process management through syscalls, an agent's tool calls in Rnix are carried out by the kernel as syscalls that access VFS devices, manage child processes, and update the context space.

### Unix Analogy

| Rnix Syscall | Unix Equivalent | Description |
|-------------|----------------|-------------|
| Spawn | fork + exec | Create and start new process |
| Kill | kill(2) | Send a signal to a process |
| Wait | waitpid(2) | Wait for process to finish and reclaim resources |
| Open | open(2) | Open device path, get file descriptor |
| Read | read(2) | Read data from file descriptor |
| Write | write(2) | Write data to file descriptor |
| Close | close(2) | Close file descriptor |
| Stat | stat(2) | Get path metadata |
| CtxAlloc | mmap/brk | Allocate context space |
| CtxRead | Memory read | Read context content |
| CtxWrite | Memory write | Write context content |
| CtxFree | munmap | Free context space |

### Syscall Classification Table

Rnix's kernel interface is composed of multiple sub-interfaces. The most important ones:

**Processes (ProcessManager, SubtreeManager, SignalManager)**

| Syscall | Signature Summary | Description |
|---------|-------------------|-------------|
| Spawn | `Spawn(intent, agent, opts) → PID` | Create and start agent process |
| Kill | `Kill(pid, signal) → error` | Send a signal to a process |
| Wait | `Wait(pid) → ExitStatus` | Wait for process to finish, reclaim resources |
| SuspendSubtree | `SuspendSubtree(pid) → affected` | Suspend a process and its running descendants |
| ResumeSubtree | `ResumeSubtree(pid) → affected, skipped` | Continue a process and its suspended descendants |
| Signal | `Signal(pid, signal) → error` | Deliver a signal |

**Context Management**

| Syscall | Signature Summary | Description |
|---------|-------------------|-------------|
| CtxAlloc | `CtxAlloc(size) → CtxID` | Allocate new context space (size 0 = no message limit) |
| CtxRead | `CtxRead(cid, offset, length) → []byte` | Read context content |
| CtxWrite | `CtxWrite(cid, offset, data) → error` | Write context content |
| CtxFree | `CtxFree(cid) → error` | Free context space |

**File System**

| Syscall | Signature Summary | Description |
|---------|-------------------|-------------|
| Open | `Open(pid, path, flags) → FD` | Open device path, allocate file descriptor |
| Read | `Read(pid, fd, length) → []byte` | Read from file descriptor |
| Write | `Write(ctx, pid, fd, data) → error` | Write to file descriptor |
| Close | `Close(pid, fd) → error` | Close file descriptor |
| Stat | `Stat(path) → FileStat` | Query path metadata |

### Example: Syscall Sequence in a Process Lifecycle

Using `rnix -i "Analyze code" --agent=code-analyst` as an example, the sequence from process creation through the first tool call looks like this (simplified; each event is recorded when the call returns):

```
[  0.001s] CtxAlloc(size=0) → 1    3µs
[  0.001s] CtxWrite(cid=1, op="AppendMessage", role="user") → <nil>    2µs
[  0.002s] Open(flags=2, path="/dev/llm/claude") → 3    45µs  ← LLM call
[  0.012s] Spawn(agent="code-analyst", ...) → 1    12ms
[  0.013s] CtxRead(cid=1, op="BuildPrompt") → <nil>    80µs
[  5.214s] Write(fd=3, model="haiku", reasoning_effort="", size=18234) → <nil>    5.20s  ← slow op
[  5.214s] Read(fd=3, length=1048576) → 892    5µs
[  5.215s] CtxWrite(cid=1, op="AppendAssistantWithToolCalls") → <nil>    4µs
[  5.216s] Open(flags=0, path="/dev/fs/src/main.go") → 4    60µs
[  5.216s] Read(fd=4, length=1048576) → 3120    90µs
[  5.216s] Close(fd=4) → <nil>    2µs
[  5.217s] CtxWrite(cid=1, op="AppendToolResult", tool="Read") → <nil>    3µs
...
```

When the process ends, the kernel closes its remaining file descriptors and frees its context without separate events.

### SyscallError Error Model

Each syscall returns a structured `SyscallError` on failure, containing complete diagnostic information:

| Field | Description | Example |
|-------|-------------|---------|
| Syscall | Name of the failed syscall | `"Spawn"`, `"Open"`, `"CtxWrite"` |
| PID | PID of the process that initiated the syscall | `1` |
| Device | VFS path involved | `"/dev/llm/claude"` |
| Err | Underlying error | `"context deadline exceeded"` |
| Code | Classification error code | `TIMEOUT`, `NOT_FOUND`, `PERMISSION`, `INTERNAL`, `DRIVER`, `INVALID`, `RATE_LIMIT`, … (see [Error Codes](/reference/errors)) |

Formatted output: `[TIMEOUT] PID 1 Spawn: /dev/llm/claude (context deadline exceeded)`

### SyscallEvent Debug Tracing

Syscalls are automatically recorded as `SyscallEvent`s, delivered via the process's DebugChan (buffer 256) and written to `events.jsonl`. When the buffer is full, the oldest events are dropped without blocking syscall execution; `events.jsonl` still has them.

Each SyscallEvent contains:

| Field | Description |
|-------|-------------|
| Timestamp | Offset relative to process creation time |
| PID | Process identifier |
| Syscall | Syscall or event name (besides syscalls there are events such as `ReasonStep` and `Compact`) |
| Args | Call arguments (key-value pairs) |
| Result | Return value |
| Err | Error information |
| Duration | Syscall execution time |
| TraceID / SpanID | Distributed tracing identifiers, if any |

Use `rnix strace <pid>` to consume these events in real-time, similar to Unix `strace`:

```bash
$ rnix strace 1
[strace] attached to PID 1
[  0.002s] Open(flags=2, path="/dev/llm/claude") → 3    45µs  ← LLM call
[  5.214s] Write(fd=3, model="haiku", reasoning_effort="", size=18234) → <nil>    5.20s  ← slow op
[  5.214s] Read(fd=3, length=1048576) → 892    5µs
...
[strace] detached from PID 1 (process exited)
```

---

## 5. Concept Relationships Overview

### Call Chain Architecture Diagram

```
User / CLI (Client Mode)
    │
    │  Unix Domain Socket (IPC)
    ▼
┌──────────────────────────────────────────┐
│        Daemon (Background Process)       │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │          IPC Server                │  │
│  │  Receive request → Route → Stream  │  │
│  └───────────────┬────────────────────┘  │
│                  │                       │
│  ┌───────────────▼────────────────────┐  │
│  │          Kernel                    │  │
│  │  Process table + Supervisors       │  │
│  │  + Context Manager                 │  │
│  │                                    │  │
│  │  ┌─────────┐    ┌──────────────┐   │  │
│  │  │ Process  │───→│ reasonStep() │   │  │
│  │  │ Table    │    │ Reasoning    │   │  │
│  │  └─────────┘    └──────┬───────┘   │  │
│  │                        │ Syscall   │  │
│  │                        ▼           │  │
│  │  ┌────────────────────────────┐    │  │
│  │  │     VFS (Virtual FS)       │    │  │
│  │  │  Open / Read / Write / Close│   │  │
│  │  └─────────────┬──────────────┘    │  │
│  │                │ DeviceRegistry    │  │
│  │                ▼                   │  │
│  │  ┌──────┬──────┬───────┬───────┐   │  │
│  │  │/dev/ │/dev/ │/dev/  │/proc/ │   │  │
│  │  │llm/  │fs    │shell  │{pid}/ │   │  │
│  │  │...   │      │       │status │   │  │
│  │  └──┬───┴──┬───┴───┬───┴───┬───┘   │  │
│  └─────┼──────┼───────┼───────┼───────┘  │
└────────┼──────┼───────┼───────┼──────────┘
         ▼      ▼       ▼       ▼
       LLM     Host    Shell   Process
       API     File    Command Runtime
      or CLI   System  Exec    Status
```

The daemon is a hidden background process (`rnix daemon --internal`) that starts automatically on first `rnix` command execution. All CLI operations (spawn, ps, kill, strace) are client requests sent to the daemon's IPC Server via Unix domain socket, which routes them to the kernel for execution. This architecture allows multiple terminals to share the same kernel's process table.

The IPC Server uses a **request-loop connection model**: a single connection can send multiple non-streaming requests (Ping, ListProcs, Kill), with the server continuing to wait for the next request after processing. Streaming methods (Spawn, AttachDebug) manage connection lifecycle within the handler, closing the connection when the stream ends. This means `EnsureDaemon()`'s Ping health check and the subsequent Spawn request can reuse the same connection.

### End-to-End Data Flow

Using `rnix -i "Analyze code" --agent=code-analyst` as an example, the complete request path:

```
User input: rnix -i "Analyze code" --agent=code-analyst
    │
    ▼
cmd/rnix/main.go (CLI Client)
    │  1. Parse --agent flag
    │  2. EnsureDaemon() — detect/start daemon (Ping reuses same connection)
    │     and connect to its socket
    │  3. Client.SpawnAndWatch() — send Spawn request on same connection
    │
    │         Unix Domain Socket
    ▼
┌─── Daemon (IPC Server) ─────────────────┐
│                                          │
│  Receive SpawnRequest                    │
│    │                                     │
│    ▼                                     │
│  AgentLoader.Load("code-analyst")        │
│    │  → Read agents/code-analyst/        │
│    │  → Parse skills → SkillLoader       │
│    │  → Aggregate AllowedTools, Prompt   │
│    ▼                                     │
│  kernel.Spawn(intent, agentInfo, opts)   │
│    │  1. CtxAlloc → Allocate context     │
│    │  2. Set the system prompt sections  │
│    │  3. AppendMessage(user, "Analyze")  │
│    │  4. Open("/dev/llm/...") → FD 3     │
│    │  5. Start goroutine → reasonStep    │
│    ▼                                     │
│  reasonStep loop:                        │
│    │  BuildPrompt → Write → Read → Parse │
│    │  ├── No tool calls → Final result   │
│    │  └── Tool calls → Run, then repeat  │
│    ▼                                     │
│  Process complete → callbackMux routes   │
│    │  StreamEvent streaming              │
│    │                                     │
│  Stream ends → kern.Reap(pid)            │
│    │  Close DebugChan → CtxFree → Dead   │
└────┼─────────────────────────────────────┘
     │  Unix Domain Socket (StreamEvents)
     ▼
CLI Client receives ProgressEvent → formatted output:
    [kernel] spawning PID 1 (uuid: …3f9a21, deepseek/deepseek-flash)...
    [agent/1] step 1: ...
    ══ Result ══...
    [kernel] PID 1 exited(0) | deepseek/deepseek-flash | tokens: 1234 | elapsed: 6.2s
```

The CLI never calls the kernel directly; it acts as an IPC client sending requests to the daemon. The daemon's `callbackMux` routes each process's progress events to the corresponding client connection, enabling streaming output. After the Spawn stream ends, the IPC Server calls `kernel.Reap(pid)` to clean up the Zombie process (close DebugChan, free context, save the final process info).

### strace Debug Data Flow

The `strace` command implements syscall tracing by consuming a process's DebugChan across terminals via IPC. You can run `rnix strace <pid>` from any terminal on any running process, without needing to be in the terminal that started the process; for a finished process it shows the recorded events:

```
Inside daemon:
  syscall execution
      │
      ▼
  syscall returns → build SyscallEvent (Timestamp/PID/Syscall/Args/Result/Err/Duration)
      │
      ├──→ events.jsonl
      ▼
  EmitEvent(proc.DebugChan, event)  [non-blocking, drops the oldest event when full]
      │
      ▼
  IPC Server handleAttachDebug → read DebugChan → serialize as StreamEvent
      │
      │  Unix Domain Socket (streaming SyscallEvents)
      ▼
Any terminal:
  rnix strace <pid> → IPC Client.AttachDebug → receive StreamEvent → formatted output
      Format: [N.NNNs] SyscallName(args) → result    duration
```
