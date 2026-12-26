## 2. VFS Path Specification

### 2.1 Overview

VFS (Virtual File System) is Rnix's unified resource abstraction layer, following the Unix "everything is a file" philosophy. All external resources are accessed through VFS device paths.

**Device Model:** Each VFS path maps to a `VFSFileFactory`, managed by `DeviceRegistry` for registration and lookup.

**Path Matching Mechanism:**

1. **Exact match** — path matches the registered path exactly
2. **Longest prefix match** — path starts with a registered path, the longest prefix is selected; the remaining part is passed as `subpath` to the device factory

**Registered Device Paths:**

| VFS Path | Driver Module | Tools | Description |
|---------|---------|---------|------|
| `/dev/llm/<provider>` | `drivers/llm` | — | LLM calls; one device per provider in `providers.yaml` |
| `/dev/fs` | `drivers/fs` | `Read`, `Write`, `Edit`, `Glob`, `Grep` | Host filesystem (subpath used as file path) |
| `/dev/shell` | `drivers/shell` | `Bash` | Shell command execution |
| `/dev/web` | `drivers/web` | `WebFetch`, `WebSearch` | Web access (fetch + search) |
| `/dev/lsp` | `drivers/lsp` | `LSP` | LSP-based code intelligence |
| `/dev/tasks` | `drivers/tasks` | `TaskCreate`, `TaskUpdate`, `TaskList`, `TaskGet` | Task list |
| `/dev/memory/commit` | `drivers/memory` | `MemoryCommit` | Persistent knowledge |
| `/dev/memory/recall` | `drivers/memory` | `MemoryRecall` | Search past sessions and knowledge |
| `/dev/memory/profile` | `drivers/memory` | `MemoryProfile` | User profile |
| `/dev/skills/manage` | `drivers/skills` | `SkillManage` | Create, change or delete skills; off by default |
| `/dev/intent` | `drivers/intent` | `IntentDecompose`, `IntentStatus`, `IntentConfirm`, `IntentExecute` | Intent decomposition and execution |
| `/dev/tty` | `drivers/tty` | `AskUserQuestion` | Questions to the user |
| `/dev/cron` | `drivers/cron` | `CronCreate`, `CronList`, `CronDelete` | Scheduled jobs |
| `/mnt/mcp/{pid}-{server}` | `drivers/mcp` | Tools of the MCP server | MCP servers mounted for a process |
| `/proc` | `vfs/proc.go` | — | Dynamic process information |

Devices are registered when the daemon starts; MCP servers are mounted when a process that uses them starts. The LLM uses a device through its tools: the kernel opens the device, writes the tool parameters as JSON, reads the result and closes it.

Before each tool call the kernel checks the process's limits: denied devices first, then the tool whitelist, then the device whitelist. An MCP mount can only be used by the process it belongs to.

### 2.2 /dev/llm/{provider} — LLM Driver Devices

The device name is the provider's `name` in `providers.yaml`, for example `/dev/llm/claude`. The `driver` field decides how it is called: `claude-cli`, `cursor-cli`, `codex-cli`, `qwen-cli`, `openai`, `openai-responses`, `anthropic` or `gemini`. See [LLM Providers](/guide/llm-providers).

**Write Request Format (JSON, main fields):**

```json
{
  "intent": "Analyze code",
  "system_prompt": "...",
  "model": "deepseek-flash",
  "reasoning_effort": "high",
  "max_turns": 1,
  "timeout_ms": 30000,
  "messages": [{"role": "user", "content": "..."}],
  "tools": []
}
```

**Read Response Format (JSON, main fields):**

```json
{
  "content": "LLM response content",
  "tool_calls": [],
  "stop_reason": "end_turn",
  "tokens_used": 1234,
  "input_tokens": 1000,
  "output_tokens": 234
}
```

**Underlying Implementation:** Each Write is one LLM call: an HTTP request for API drivers, or one run of the external program for CLI drivers. Both can be cancelled through the context (for example by `rnix kill`).

### 2.3 Cursor CLI Driver

Differences of the `cursor-cli` driver from `claude-cli`:

- Runs Cursor's `agent --print` command and sends the prompt through standard input
- There is no system prompt parameter; the system prompt is placed in front of the prompt between `[System Instructions]` markers
- `max_turns` and `reasoning_effort` are ignored

**Provider Selection:** Use the `--provider` CLI flag or the `models.provider` field of agent.yaml.

### 2.4 /dev/fs — Host Filesystem Device

**Path Resolution:** `/dev/fs/path/to/file` -> subpath = `/path/to/file`. Relative paths in tool parameters are resolved against the process's working directory.

**Read-only open:** Reading the file descriptor returns the file content.

**Read-write open:** Write one JSON request, then read the result:

```json
{"op": "read", "offset": 1, "limit": 200}
{"op": "edit", "old_string": "foo", "new_string": "bar", "replace_all": false}
{"op": "glob", "pattern": "**/*.go"}
{"op": "grep", "pattern": "TODO", "output_mode": "content"}
{"content": "new file content"}
```

| Tool | Parameters |
|------|------|
| `Read` | `path`, `offset`, `limit` |
| `Write` | `path`, `content` |
| `Edit` | `path`, `old_string`, `new_string`, `replace_all` |
| `Glob` | `pattern`, `path`, `head_limit` (default 100) |
| `Grep` | `pattern`, `path`, `output_mode` (`content` / `files_with_matches` / `count`), `case_insensitive`, `glob`, `context`, `head_limit` |

Writes are limited to the working directory, and some credential and configuration paths are refused with `PERMISSION`. See [Security](/guide/security#file-access).

### 2.5 /dev/shell — Shell Execution Device

**Write Request Format (`Bash` parameters):**

```json
{"command": "go test ./...", "timeout": 300}
```

- `command` runs with `sh -c` in the process's working directory, with the current user's permissions.
- `timeout` is in seconds, at most 600. The default is 120 seconds and can be changed with `shell.command_timeout_seconds` in the global `config.yaml`.
- A non-zero exit is reported as `exit_code: N` in the output; it is not a device error.
- Output longer than 30,000 characters is returned with its middle cut out.
- Some destructive commands are refused, and the environment does not contain Rnix's own API keys. See [Security](/guide/security).

### 2.6 /proc/{pid}/ — Dynamic Process Information

**Read-only filesystem** — Write operations return a `PERMISSION` error.

**Sub-paths:**

| Sub-path | Format | Content |
|--------|------|------|
| `/proc/{pid}/status` | JSON | Process status snapshot |
| `/proc/{pid}/intent` | Plain text | Original intent string |
| `/proc/{pid}/context` | Plain text | Context summary: message counts by role, system prompt length, start of the last message |

**`/proc/{pid}/status` JSON Format:**

```json
{
    "pid": 1,
    "ppid": 0,
    "state": "running",
    "intent": "Analyze code",
    "skills": ["code-analysis"],
    "tokens_used": 456,
    "elapsed_ms": 3200,
    "allowed_devices": ["/dev/fs", "/dev/shell"]
}
```

`reasoning_effort`, `context_budget` and `denied_devices` are added when they are set.

**Snapshot Semantics:** Content is generated as a snapshot at Open time; subsequent Read operations read the snapshot data.

### 2.7 /dev/memory/commit — Persistent Memory Device

Stores knowledge in one of two scopes: `memory` (project, default) and `global_memory` (global). New content is scanned before it is stored. See [Memory System](/guide/memory-system).

**Write Request Format (JSON):**

```json
{
  "action": "add|replace|remove|snapshot|capacity",
  "target": "memory|global_memory",
  "content": "knowledge entry text",
  "old": "existing entry for replace/remove",
  "new": "replacement text for replace"
}
```

**Actions:** `add` — append a knowledge entry; `replace` — swap old→new; `remove` — delete the matching entry; `snapshot` — read all entries; `capacity` — check remaining capacity.

**Read Response:** JSON with `ok`, and depending on the action `message`, `error`, `snapshot`, `used` and `limit`.

### 2.8 /dev/memory/recall — Knowledge Search Device

Read-only search over past sessions and stored knowledge.

**Write Request Format (JSON):**

```json
{
  "query": "search keywords",
  "max_results": 20,
  "summarize": false
}
```

**Read Response:** Entries that contain all the query words, newest first. With `summarize: true`, an LLM also condenses the results into a short summary.

### 2.9 /dev/memory/profile — User Profile Device

Manages the user profile (role, preferences, expertise). Same actions as `/dev/memory/commit`, without `target`. The device exists only while `memory.user_profile.enabled` is on (the default).

**Write Request Format (JSON):**

```json
{
  "action": "add|replace|remove|snapshot|capacity",
  "content": "user preference or profile entry",
  "old": "existing entry",
  "new": "replacement"
}
```

### 2.10 /dev/tasks — Task Management Device

A task list shared by the processes of one project. Tasks are kept in memory and are lost when the daemon stops.

| Tool | Parameters |
|------|------|
| `TaskCreate` | `subject`, `description`, `status`, `owner`, `addBlocks`, `addBlockedBy` |
| `TaskUpdate` | `id` plus the fields to change |
| `TaskList` | `status` (optional filter) |
| `TaskGet` | `id` |

Statuses: `pending`, `in_progress`, `completed`, `deleted`.

### 2.11 /dev/tty — Interactive User Q&A Device

Lets an agent ask the user 1–4 questions during execution. The call blocks until the user answers, and fails with `TIMEOUT` after 5 minutes.

**Write Request Format (JSON):**

```json
{
  "questions": [
    {
      "question": "Which approach do you prefer?",
      "options": ["Option A", "Option B"],
      "multi_select": false
    }
  ]
}
```

### 2.12 /dev/skills/manage — Dynamic Skill Management Device

Lets agents create, change or delete skills in the project's `.rnix/skills/` directory. The device exists only when `memory.skills.dynamic_manage: true` is set in the global `config.yaml`.

**Write Request Format (JSON):**

```json
{
  "action": "create|patch|delete",
  "name": "skill-name",
  "description": "What the skill does",
  "allowed_tools": "Read Bash",
  "body": "# Skill instructions in markdown"
}
```

`allowed_tools` cannot contain tools that the calling process itself may not use.

### 2.13 /dev/web — Web Access Device

| Tool | Parameters | Description |
|------|------|------|
| `WebFetch` | `url`, `prompt` | Fetches a page and converts HTML to Markdown. With `prompt`, an LLM extracts what the prompt asks for |
| `WebSearch` | `query`, `allowed_domains`, `blocked_domains`, `max_results` (1–20, default 5) | Searches the web. See [Web Search](/guide/web-search) |

Fetched pages are cached for 15 minutes. `http` addresses are upgraded to `https`. A redirect to another domain is reported instead of followed. Local and private network addresses are refused by default; see [Security](/guide/security#network-access).

### 2.14 /dev/lsp — LSP Code Intelligence Device

Language Server Protocol integration for code intelligence. Default server: `gopls`; set the `RNIX_LSP_COMMAND` environment variable of the daemon to use another one.

**Parameters:** `operation`, `filePath`, `line`, `character`, `query`, `item`.

**Operations:** `goToDefinition`, `findReferences`, `hover`, `documentSymbol`, `workspaceSymbol`, `goToImplementation`, `prepareCallHierarchy`, `incomingCalls`, `outgoingCalls`.

### 2.15 /dev/cron — Scheduled Jobs Device

Manages recurring jobs. When a job triggers, it spawns a new agent process.

**`CronCreate` parameters:**

| Parameter | Default | Description |
|------|------|------|
| `schedule` | — | 5-field cron expression, `@every <duration>`, or `@hourly` / `@daily` / `@weekly` / `@monthly` |
| `prompt` | — | Intent of the spawned process |
| `agent` | `stem` | Agent to use |
| `durable` | `false` | Keep the job across daemon restarts |

Jobs that are not durable are lost when the daemon stops and expire after 7 days. At most 50 jobs can exist. A trigger is skipped while the previous run of the same job has not ended. `CronList` lists the jobs; `CronDelete` removes one by `id`.

### 2.16 /dev/intent — Intent Device

Breaks a goal into a tree of sub-tasks and executes it. See [Intent System](/guide/intent-system).

| Tool | Parameters |
|------|------|
| `IntentDecompose` | `intent`, `model`, `provider`, `auto_start` |
| `IntentStatus` | `intent_id` |
| `IntentConfirm` | `intent_id` |
| `IntentExecute` | `intent_id` |

Child processes started with the `Agent` tool cannot use this device.

### 2.17 Agent and Skill Definitions

Agents and Skills are read directly from the filesystem by `AgentLoader` and `SkillLoader`, not through a VFS device. See [Agent & Skill Manifests](/reference/agents-skills).

**Agent Directory Structure:**

```
agents/{agent-name}/
├── agent.yaml        # Agent configuration manifest
└── instructions.md   # Agent role instructions (system prompt)
```

**Skill Directory Structure:**

```
skills/{skill-name}/
└── SKILL.md          # Skill definition (YAML frontmatter + Markdown body)
```

### 2.18 VFSFile Interface and OpenFlag Enum

All device drivers must implement the `VFSFile` interface:

```go
type VFSFile interface {
    Read(length int) ([]byte, error)
    Write(ctx context.Context, data []byte) error
    Close() error
    Stat() (FileStat, error)
}
```

**VFSFileFactory Signature:**

```go
type VFSFileFactory func(subpath string, flags OpenFlag, workDir string) (VFSFile, error)
```

`workDir` is the working directory of the process that opens the device.

**Tool definitions:** A driver offers tools to the LLM by implementing `ToolDescriptor`:

```go
type ToolDescriptor interface {
    ToolDefs() []ToolDef
}
```

A `ToolDef` holds the tool's name, description and parameters, and states whether it is read-only, safe to run concurrently or destructive, how long its result may be, and whether it is loaded only on demand (through `ToolSearch`).

**OpenFlag Enum:**

| Constant | Value | Description |
|------|-----|------|
| `O_RDONLY` | `0` | Read-only |
| `O_WRONLY` | `1` | Write-only |
| `O_RDWR` | `2` | Read-write |

### 2.19 FD Allocation Rules

- **Starting value:** 3 (0/1/2 reserved for stdin/stdout/stderr)
- **Allocation method:** Per-process independent `fdTable` with an internal `nextFD` counter that increments monotonically
- **Scope:** Each `Process` has its own independent `FDTable`
- **Release:** `Close` atomically removes the FD from `fdTable`; on process exit, `CloseAll` closes all open FDs

---
