# Memory System

Rnix provides a persistent memory subsystem that lets agents keep knowledge across sessions: commit important facts, recall them later, and maintain a user profile.

---

## Architecture

Memory has two scopes, plus a user profile. `<data-dir>` is `~/.local/share/rnix` by default (see [Configuration](/guide/configuration)).

| Target | Content | File |
|--------|---------|------|
| `memory` | Knowledge of the current project | `<data-dir>/projects/<project-id>/memory/MEMORY.md` |
| `global_memory` | Knowledge shared by all projects | `~/.config/rnix/memory/MEMORY.md` |
| `user` | User profile, kept per project | `<data-dir>/projects/<project-id>/memory/USER.md` |

The files are plain text; each entry starts with `§`.

### Kernel Components

| Component | Location | Role |
|-----------|----------|------|
| `MemoryStore` | `kernel/memory/store.go` | API for all targets, with content scanning |
| `FileMemoryProvider` | `kernel/memory/provider.go` | File-based storage |
| `RecallIndex` | `kernel/memory/recall.go` | Keyword index over past sessions and memory entries |
| `WritebackWorker` | `kernel/memory/writeback.go` | Knowledge extraction from completed processes |
| `ScanContent` | `kernel/memory/scanner.go` | Content scanning before writes |

### Injection into the Prompt

When a process starts, the global memory, the project memory and the user profile are added to its system prompt. The prompt is frozen at that point: entries written later, including the process's own, are seen by processes started afterwards.

---

## VFS Devices

The memory subsystem exposes three VFS devices, each with one tool:

### /dev/memory/commit

Tool `MemoryCommit`. Reads and writes knowledge entries:

| Action | Description |
|--------|-------------|
| `add` | Append a new knowledge entry |
| `replace` | Swap an existing entry (`old`, exact match) with new content (`new`) |
| `remove` | Delete an entry (`old`, exact match) |
| `snapshot` | Read all current entries |
| `capacity` | Check used and maximum characters |

**Dual scope:** Set `target` to `"memory"` (project, default) or `"global_memory"` (global).

**Example request:**

```json
{
  "action": "add",
  "target": "memory",
  "content": "The API uses JWT authentication with RS256 signing"
}
```

When the character limit is reached, `add` returns an error; replace or remove entries to make room.

### /dev/memory/recall

Tool `MemoryRecall`. Searches past sessions and memory entries. Read-only.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | `string` | — | Search keywords |
| `max_results` | `int` | `20` | Maximum results |
| `summarize` | `bool` | `false` | Let an LLM condense the results (requires writeback to be enabled) |

An entry matches only if it contains all the query words, so use few and specific keywords. Results are sorted newest first and cover all projects.

**Example request:**

```json
{
  "query": "authentication RS256",
  "max_results": 10,
  "summarize": true
}
```

### /dev/memory/profile

Tool `MemoryProfile`. Manages the user profile (role, preferences, expertise). Same actions as `/dev/memory/commit`, without `target`.

**Example request:**

```json
{
  "action": "add",
  "content": "User prefers concise code comments in English"
}
```

---

## Security Scanning

Memory is injected into the prompts of later processes, so new content is scanned with `ScanContent()` before it is stored. The scanner rejects content containing:

- Hidden Unicode or control characters
- Prompt-injection phrases, such as requests to ignore previous instructions
- Phrases that try to change the agent's role
- Commands that send secrets out or read `.env` files

Rejected writes return an error with the reason.

::: warning
Do not store API keys or passwords in memory: entries are kept as plain text and sent to the LLM provider as part of the prompt.
:::

---

## Writeback

When a process completes, Rnix extracts useful knowledge from the conversation in the background and stores it in the project or global memory. It runs only when the process:

- completed successfully (`writeback.require_success`), and
- made at least 5 tool-call steps (`writeback.trigger_threshold`).

An LLM extracts at most 5 entries per process. Writeback does not delay the end of the process.

---

## MEMORY.md as a Recall Source

The entries in `MEMORY.md` can be found with `/dev/memory/recall` together with past sessions:

- **On commit** — every write through `/dev/memory/commit` updates the shared index immediately, so other processes can recall the entry without a restart.
- **On daemon startup** — the daemon reads each `MEMORY.md` and rebuilds its entries in the index. Until the index is ready, a query returns an error asking to try again shortly.

The user profile (`USER.md`) is not indexed; it only appears in the system prompt.

---

## Configuration

Memory settings go in the `memory` section of the global `~/.config/rnix/config.yaml`. Restart the daemon after a change. The values below are the defaults:

```yaml
memory:
  enabled: true
  store:
    memory_char_limit: 4096   # per MEMORY.md
    user_char_limit: 2048     # USER.md
  writeback:
    enabled: true
    model: ""                 # empty = provider default
    trigger_threshold: 5
    require_success: true
  recall:
    enabled: true
    max_results: 20
  user_profile:
    enabled: true
  inject:
    order: global_first       # or project_first
  skills:
    dynamic_manage: false     # true enables /dev/skills/manage
```

---

## Related Documentation

- [VFS Path Specification](/reference/vfs) — Device path details
- [Configuration](/guide/configuration) — Configuration files
- [Autonomous Agents](/guide/autonomous-agents) — How agents use memory
