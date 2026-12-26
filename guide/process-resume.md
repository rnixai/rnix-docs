# Process Pause, Resume & Recovery

A process can be paused in the middle of its work, survive a daemon restart, and continue from disk. Processes that have already ended can be continued too.

---

## Design Philosophy

Traditional Unix treats "dead" as terminal — once a process exits, it's gone. Rnix treats **Dead as a frozen state**: the process data stays on disk until garbage collection removes it. Any Dead, Zombie, or Suspended process can be continued with `rnix resume`.

**Key principle**: Resuming builds a new running process from the saved history. It gets a new PID but keeps its UUID, so use the UUID to refer to a process over time (`rnix ps -a --uuid`).

---

## Process States

| State | Meaning | Can Resume? |
|-------|---------|-------------|
| **Created** | Allocated, not yet started | — |
| **Running** | Reasoning loop active | — |
| **Suspended** | Paused by the user or by the kernel | Yes |
| **Zombie** | Ended, resources not yet released | Yes |
| **Dead** | Ended, resources released | Yes |

Process data is kept in `<data-dir>/projects/<project-id>/steps/<uuid>/`, where `<data-dir>` is `~/.local/share/rnix` by default. Processes started without a project use `<data-dir>/global/steps/<uuid>/`.

### Automatic Suspensions

The kernel also suspends processes on its own. The reason is shown as `suspend_reason`:

| Reason | Trigger | How it resumes |
|--------|---------|----------------|
| `quota_exhausted` | Provider quota window exhausted, or the required wait exceeds the retry budget | Automatically when the window declared by the provider resets (`resume_at_ms`); otherwise `rnix resume` |
| `context_full` | One step's input exceeds `context_budget`, even after compaction | `rnix resume` — the context is compacted before the loop continues |
| `loop_detected` | Same action and result repeated 2× the loop threshold | `rnix resume` (consider `--new-input` to steer) |
| `budget_exhausted` | `max_tokens` or `max_cost` used up | `rnix resume` |
| `daemon_shutdown` | The daemon stopped while the process was running | Automatically when the daemon starts again |

Processes you pause yourself have the reason `user_suspended` (`rnix suspend`) or `user_paused` (Dashboard or `SIGPAUSE`).

Supervisors do not restart children that you paused or that are suspended by `quota_exhausted`; they wait until the child continues. For the other automatic suspensions the restart policy applies: the old process is ended first and a new one is started.

### Suspend and Resume

```bash
rnix suspend <pid>             # Pause one running process
rnix resume <pid|uuid>         # Continue it
rnix resume --fork <pid|uuid>  # Continue as a new process with a new UUID
```

Suspending cancels the LLM call in progress; that step is repeated after resuming. The elapsed time stops while a process is suspended.

### Subtree Operations

`rnix suspend` affects a single process. To pause a process together with its descendants, press `p` on it in the [Dashboard](/guide/dashboard), and `r` to resume it.

```
PID 1 orchestrator (Running)
├── PID 2 coder (Running)
├── PID 3 reviewer (Running)
└── PID 4 researcher (Suspended)

# Press p on PID 1: PIDs 1, 2 and 3 are suspended. PID 4 already was.
```

Pausing and resuming act on the selected process and its descendants only. They never change its parent.

---

## Resume Modes

| Mode | Command | UUID | Use Case |
|------|---------|------|----------|
| **Continue** | `rnix resume <pid\|uuid>` | Preserved | Continue after a pause, an exit or a daemon crash |
| **Fork** | `rnix resume --fork <pid\|uuid>` | New UUID + `origin_uuid` | Git-style exploration |
| **Truncated Fork** | `rnix resume --fork --from-step N <pid\|uuid>` | New UUID | Retry from mid-history |
| **Steered Resume** | `rnix resume --new-input <text> <pid\|uuid>` | Preserved (or new, with `--fork`) | Continue with fresh input |
| **Compose Node** | `rnix compose resume --node <name>` | Reuses above | DAG node recovery |

### Continue Mode

```bash
$ rnix resume <uuid>
Process resumed: PID 5 (UUID <uuid>), continuing from step 11
```

These parts are restored:

| Content | Source |
|---------|--------|
| System prompt | `process-meta.json`, unchanged |
| Conversation | `checkpoint.json` or `steps.jsonl`, whichever is newer |
| Provider, model, tool limits, MCP servers, token counts, launch settings | `proc-info.json` |

- A process that was waiting for a child keeps waiting for the same child. If the child has ended, its result is used.
- Other tool calls that were interrupted are reported to the LLM as interrupted, so it can check what happened.
- A process that was executing an intent continues the same intent. After a crash, use `rnix intent resume <intent-id>`. See [Intent System](/guide/intent-system).

### Fork Mode

Creates a new process with a new UUID and an `origin_uuid` that points to the original. The original data is not changed:

```bash
$ rnix resume --fork <uuid>
Process forked: PID 6 (UUID <new-uuid>), continuing from step 11
```

The Lineage section of the process details in the Dashboard shows the origin and the forks. A fork does not take over the children or the intent of the original process.

### Truncated Fork

Start again from a specific step, for example to correct a mistake:

```bash
rnix resume --fork --from-step 5 <uuid>
# Restores the history up to step 5, then continues from step 6
```

> **Note**: Use `--from-step` together with `--fork`. Without `--fork`, going back to an earlier step is refused when the process has a checkpoint.

### Steered Resume (`--new-input`)

Adds a new user message after the restored conversation, so you can redirect the process while keeping its context:

```bash
rnix resume --new-input "focus only on the auth module now" <uuid>
```

Combine it with `--fork` to try a new direction without changing the original run:

```bash
rnix resume --fork --new-input "try a different approach" <uuid>
```

### CLI Providers

The `claude-cli`, `codex-cli`, `cursor-cli` and `qwen-cli` providers keep the conversation in the external CLI. Rnix stores the session ID and asks the CLI to continue the same session.

If that is not possible, Rnix prints a warning, records a `ResumeWarning` event and **starts over from the original task, so steps may be repeated**. This happens when:

- the CLI had not produced any output before the interruption;
- the CLI no longer has the session;
- the provider was changed, or a fallback provider completed a call;
- `--from-step` is used;
- `--fork` is used with `cursor-cli` or `qwen-cli`.

### Scripts and Supervisors

- A paused script (`rnix run`) or supervisor continues in place with `rnix resume` and keeps its PID. `--fork`, `--from-step` and `--new-input` are not supported.
- A script cannot continue after the daemon stops; run it again. Agents started by the script can be resumed individually.
- Supervisor trees end when the daemon stops and are created again from `init.yaml` at the next start.

---

## Checkpoint System

Checkpoints save the conversation while a process runs, so a long task does not start from zero after a crash:

- **Frequency**: Every 5 reasoning steps or 30 seconds, whichever comes first; also when a process is suspended and when the daemon stops
- **Failure semantics**: A failed checkpoint write does not stop the process
- **Damaged checkpoint**: The history is rebuilt from `steps.jsonl`

Change the frequency in `~/.config/rnix/config.yaml`:

```yaml
checkpoint:
  interval_steps: 5
  interval_seconds: 30
```

Files of a process:

```
<data-dir>/projects/<project-id>/steps/<uuid>/
├── steps.jsonl          # Reasoning steps
├── events.jsonl         # Syscall events
├── raw.jsonl            # Raw LLM requests and responses
├── ctx-profile.json     # Context heatmap snapshot
├── process-meta.json    # System prompt + tool definitions
├── proc-info.json       # Process metadata and launch settings
└── checkpoint.json      # Latest checkpoint
```

---

## Daemon Restart Persistence

- **On shutdown**: Running processes are suspended with the reason `daemon_shutdown` and saved.
- **On startup**: Suspended processes are loaded from disk and appear in `rnix ps` again, with new PIDs. Those suspended by the shutdown continue automatically; those paused for another reason stay suspended until you resume them or their quota window resets.
- **After a crash**: Processes that were running are not continued automatically. Resume them by UUID; at most the step in progress is lost.

PIDs of earlier processes are not reused after a restart.

---

## Garbage Collection

Configure cleanup in `~/.config/rnix/config.yaml`:

```yaml
gc:
  retention_days: 30        # Example. Delete processes that ended more than N days ago; default 0 = off
  max_entries: 500          # Example. Keep at most N ended processes per project; default 0 = off
  interval_seconds: 3600    # Background scan interval (min 60, default 1h)
  raw_retention_days: 30    # Delete raw.jsonl files not written for N days; default 30, 0 = off
  raw_max_total_mb: 10240   # Total size limit of raw.jsonl files, oldest deleted first; default 10240, 0 = off
  compress_after_days: 1    # Compress records of ended processes after N days; default 1, 0 = off
```

::: warning Defaults
`retention_days` and `max_entries` both default to `0`: process data is kept forever. Only `raw.jsonl` files are cleaned up by default; resuming does not need them.
:::

### GC Rules

- A process is removed when it exceeds either `retention_days` or `max_entries`
- **Running and Suspended processes are never removed**
- A process with a damaged `proc-info.json` or no end time is skipped
- Compression turns `steps.jsonl`, `events.jsonl` and `raw.jsonl` into `.zst` files (files under 64 KB are left as they are). Rnix commands read them as usual

### CLI

```bash
rnix gc --dry-run          # Preview candidates (table)
rnix gc --dry-run --json   # Preview candidates (JSON, script-friendly)
rnix gc                    # Execute cleanup; >100 entries prompts [y/N]
rnix gc --force            # Skip confirmation
rnix gc --json             # JSON output (implies --force)
```

---

## Commands

| Command | Description |
|---------|-------------|
| `rnix suspend <pid>` | Suspend a process |
| `rnix resume <pid\|uuid>` | Continue a process |
| `rnix resume --fork <pid\|uuid>` | Continue as a new process with a new UUID |
| `rnix resume --fork --from-step N <pid\|uuid>` | Fork from step N |
| `rnix resume --new-input <text> <pid\|uuid>` | Continue with a new user message |
| `rnix compose resume --node <name>` | Resume a compose DAG node |
| `rnix intent resume <intent-id>` | Continue an interrupted intent |
| `rnix ps -a --uuid` | List all processes, including ended ones, with UUIDs |
| `rnix gc` | Remove old process data |

---

## Related Documentation

- [Core Concepts](/guide/concepts) — Process lifecycle and state machine
- [Dashboard](/guide/dashboard) — Visual process management with pause/resume
- [Configuration](/guide/configuration) — GC settings
- [Monitoring](/guide/monitoring) — Heartbeat monitor and supervisor trees
