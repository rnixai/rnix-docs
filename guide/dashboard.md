# Visual Debugging Dashboard

The `rnix dashboard` command opens a full-screen terminal interface for watching and debugging processes. The process tree is on the left. The right side shows one pane at a time: timeline, context heatmap, details, intents, security, traces, or evaluation.

---

## Overview

```bash
rnix dashboard                     # all processes
rnix dashboard --pid 12            # start with PID 12 selected
rnix dashboard --follow            # follow the most active process
rnix dashboard --load <record-id>  # replay a recording, no daemon needed
rnix -i "Analyze the project" --dashboard
```

```
┌──────────────────────────────────────────────────────┐
│ Title bar                                            │
├───────────────────┬──────────────────────────────────┤
│ 1 Agent Tree      │ Right pane, one of:              │
│                   │ 2 Timeline (default)  3 Heatmap  │
│                   │ 4 Detail    5 Intent  6 Security │
│                   │ 7 Trace     8 Eval               │
├───────────────────┴──────────────────────────────────┤
│ Detail card for the selected process                 │
├──────────────────────────────────────────────────────┤
│ Status bar                                           │
└──────────────────────────────────────────────────────┘
```

The process selected in the tree decides what the other panes show. Press `?` at any time for the list of keys.

Set `RNIX_ASCII=1` if your terminal cannot display the Unicode symbols.

---

## Views

The status bar shows the current view:

| View | Description | Key |
|------|-------------|-----|
| `[MONITOR]` | Tree on the left, one pane on the right (default) | — |
| `[EXPANDED]` | The focused pane fills the screen | `z`, then `z` or `Esc` to go back |
| `[INSPECTOR]` | Step Inspector: one reasoning step in full | `L` |
| `[DEBUG]` | Tree plus a combined stream of steps and syscalls | `d` |
| `[REPLAY]` | Playback of a recording | `--load` |

---

## Panes

### Agent Tree Pane

Shows all processes with their parent-child relationships. Processes that have finished stay in the same tree as the running ones.

- Each row shows the intent, the PID, the state, the start time, tokens, and the elapsed time. Live processes also show how full the context is, as `ctx:N%`. Finished ones show `✓` or `✗`.
- Processes loaded from disk have no PID any more and are listed by the last 6 characters of their UUID.
- State marks: `🟢` running, `🟡` suspended, followed by a short reason, `⏸` paused. Failed processes are shown in red.
- `●` at the end of a row means that the process is being recorded.
- Finished subtrees can be folded with `Enter`; a folded one is marked with `▶`.
- The elapsed time does not include time spent paused.
- When the pane is expanded with `z`, a summary line counts running, done, failed, and interrupted processes, and `/` searches the tree.

Long histories are loaded page by page, newest first. Scroll to the bottom of the tree to load older processes.

### Timeline Pane {#tracing-timeline-pane}

Lists the reasoning steps of the selected process together with system events such as compaction, stalls, and exits.

- **Order**: oldest first. Press `o` to reverse it.
- **Three levels of detail**: the one-line summary, the expanded step (`Enter` or `v`), and the debug detail with the messages sent to the LLM (`V`).
- **Folding**: three or more consecutive steps with the same tool are folded into one group (`▶`). `Enter` on the group header opens or closes it, `[` and `]` jump between groups.
- **Header**: number of steps, sort direction, total tokens, and, on wide screens, how often each action occurred and the number of errors.
- **Filter**: press `f` to hide or show types of steps and events. See [Filter Mode](#filter-mode).

Script runs also show their statements here. See [Script-Runner Observability](/guide/debugging#script-runner-observability).

### Context Heatmap Pane

Shows what fills the context of the selected process:

- One segment each for the system prompt, skills, tool results, user messages, assistant messages, and leaked results (large old tool results that are still in the context)
- Every segment is listed with its tokens, its share, and its activity: active, warm, cold, or leaked
- `Enter` shows or hides the details of the selected segment

[`rnix ctx-profile`](/guide/distributed-tracing#context-memory-profiler) gives a similar analysis on the command line.

### Detail Pane

Press `4` for the full details of the selected process:

- PID, UUID, state, intent, provider, model, reasoning effort, and running time without pauses
- Allowed devices, skills, and open file descriptors
- Context: number of messages, tokens, and share of the context budget in use now
- Token spend over the whole life of the process: input, cache read, cache write, and output
- Origin and descendants of forked processes
- For the Claude CLI: the binary, the permission mode, and the detected capabilities

The two-line card below the panes shows a short version of this. For a finished process it shows the exit code, the time range, and, after a failure, the reason.

### Stall Display

When a running process has sent no sign of life for longer than its step timeout, the Detail pane adds a stall section with the stall level, the time since the last heartbeat, and a bar:

| Consecutive detections | Color |
|------------------------|-------|
| 1–2 | Yellow |
| 3 | Bold yellow |
| 4 or more | Red |

This is a warning only. The dashboard and the daemon never stop a process because of it. See [Heartbeat Monitor](/guide/monitoring#heartbeat-monitor).

### Intent Pane

Press `5` for the trees created by [`rnix apply`](/guide/intent-system):

- States: pending, decomposing, await_confirm, executing, completed, failed, interrupted
- `Enter` on a tree folds it; `Enter` on a node opens the timeline of its process

### Security Pane

Press `6` for the [immune system](/guide/security): its status, the number of known threats, the current alerts with the deviation from normal behavior, and suspended processes. `Enter` opens the timeline of the process.

### Trace Pane

Press `7` for the list of [traces](/guide/distributed-tracing). `Enter` opens the span tree with duration, tokens, and status. `Enter` on a span jumps to its process, `Esc` goes back.

### Evaluation Pane

Press `8` for data on how agents work together. It has three views, selected with `!`, `@`, and `#`, or with `h`/`l`:

- Reputation scores
- Collaboration topology
- Skill synergies

---

## Step Inspector

Press `L` to see one reasoning step of the selected process in full, or `P` in the Timeline to open it on the system prompt. It works for running and finished processes. The number keys select what is shown:

| Key | Content |
|-----|---------|
| `1` | **Conversation** — the messages with their roles |
| `2` | **System** — the system prompt |
| `3` | **Tool I/O** — input and result of the tools in this step |
| `4` | **Meta** — tokens, cache hit rate, stop reason, provider, and model |
| `5` | **Raw JSON** — the stored step record |
| `6` | **Raw I/O** — the [request and response](/guide/debugging#raw-llm-io) as sent and received |

The cache hit rate takes into account that providers count cached tokens differently (see [Prompt Caching](/guide/llm-providers#prompt-caching)). The Meta view also shows reasoning tokens if the provider reports them.

| Key | Action |
|-----|--------|
| `h`/`l` or `←`/`→` | Previous / next step |
| `H` / `L` | First / last step |
| `j`/`k`, `PgDn`/`PgUp`, `g`/`G` | Scroll |
| `/` and `?` | Search forward / backward; `n`/`N` for the next / previous match |
| `d` | Compare with another step; `dd` picks the step to compare with |
| `F` | Follow new steps |
| `y` | Copy |
| `o` | Open in `$PAGER` |
| `Esc` | Back |

---

## Debug Mode

Press `d` with a process selected. The tree stays on the left. The right side shows steps, syscalls, and thinking in one stream. Below it are the shares of the context by role and the average latency and error count per device. For finished processes the data comes from disk.

| Key | Action |
|-----|--------|
| `Tab` | Switch between tree and stream |
| `j`/`k` | Move |
| `s` | Show / hide syscalls |
| `v` or `Enter` | Expand the entry |
| `f` | Filter |
| `d` or `Esc` | Leave debug mode |

---

## Navigation

### Panes

| Key | Action |
|-----|--------|
| `1` | Focus the tree |
| `2`–`8` | Show this pane on the right |
| `Tab` / `Shift+Tab` | Switch focus between the tree and the right pane |
| `z` | Expand the focused pane / go back |
| `Esc` | Go back one level |

### Scrolling (Tree and Timeline)

| Key | Action |
|-----|--------|
| `j`/`↓`, `k`/`↑` | Down / up one visible row |
| `PgDn` / `PgUp` | Page down / up |
| `Ctrl+D` / `Ctrl+U` | Half a page down / up |
| `g`/`Home`, `G`/`End` | Top / bottom |

### Tree

| Key | Action |
|-----|--------|
| `Enter` or `Space` | Select the process, or fold / unfold a finished subtree |
| `s` | Sort by time, PID, or state |
| `o` or `S` | Reverse the sort direction |
| `f` | Fork the selected finished process |

### Timeline

| Key | Action |
|-----|--------|
| `Enter` | On a group header: fold / unfold. On a step: expand / collapse |
| `v` | Expand the step |
| `V` | Debug detail |
| `e` | Expand all steps, including new ones |
| `E` | Expand only steps with errors |
| `C` | Collapse all |
| `o` | Reverse the sort direction |
| `[` / `]` | Previous / next group; during a search, previous / next match |
| `/` | Search |
| `n` / `N` | Next / previous error; during a search, next / previous match |
| `P` | Open the Step Inspector on the system prompt |
| `f` | Filter mode |

### Filter Mode (press `f` in Timeline) {#filter-mode}

Each key hides or shows one type. The filter bar shows which types are on.

| Key | Steps | Key | Events |
|-----|-------|-----|--------|
| `t` | tool_call | `C` | compaction |
| `p` | plan | `b` | budget |
| `a` | text | `x` | spawn |
| `c` | complete | `X` | exit |
| `s` | spawn | `T` | stall |
| `r` | replan | `i` | immune |
| `z` | specialize | `S` | script |

`*` shows everything again, `f` leaves filter mode.

Use `r`, `z`, and `X` as filter keys only in [debug mode](#debug-mode). Elsewhere they keep their normal meaning: resume, expand, and dismiss alerts.

### Top to Dashboard Navigation

In `rnix top`, press `Enter` to open the dashboard for the selected process.

---

## Interactive Operations

| Key | Action |
|-----|--------|
| `p` | Pause the selected process and its subtree |
| `r` | Resume: a suspended process with its subtree, a finished one from its saved state |
| `K` | Kill the selected process (asks first; works in the tree) |
| `l` | View the log of the selected process (works in the tree) |
| `R` | Start / stop recording the selected process |
| `A` | Follow the most active process on/off |
| `a` | Open / close the alert strip |
| `X` | Dismiss all alerts |
| `d` | Debug mode |
| `L` | Step Inspector |
| `?` | Help |
| `q` | Quit |

While the alert strip is open, `[` and `]` select an alert and `Enter` jumps to its process.

### Following the Active Process

Press `A`, or start with `rnix dashboard --follow`, to always show the process that is working at the moment. The tree title then shows `[follow]`. The dashboard moves on once the current process has been quiet for 5 seconds. Following is off by default and ends when you select a process yourself.

---

## Stored Data

The dashboard can show finished processes because Rnix keeps their data on disk, in a directory `steps/<uuid>/` below the data directory (`~/.local/share/rnix` by default, separate for each project):

| File | Content |
|------|---------|
| `steps.jsonl` | Reasoning steps: action, tool calls with inputs and results, tokens, response |
| `events.jsonl` | Syscalls and system events |
| `raw.jsonl` | Raw LLM requests and responses |
| `ctx-profile.json` | Context composition for the heatmap |
| `process-meta.json` | System prompt and tool definitions |
| `proc-info.json` | Process details such as state, exit code, and token totals |

See [Garbage Collection](/guide/process-resume#garbage-collection) for how long the data is kept.

---

## Offline Replay

Open a [recording](/guide/time-travel) in the dashboard. No daemon is needed:

```bash
rnix dashboard --load <record-id>
```

| Key | Action |
|-----|--------|
| `Space` | Play / pause |
| `[` / `]` | Slower / faster (0.5× to 8×) |
| `,` / `.` | One event back / forward |
| `0` / `$` | Start / end |
| `q` | Quit |

Operations on live processes, such as pausing or killing, are not available here.

---

## Related Documentation

- [Process Resume](/guide/process-resume) — Pause, resume, and process recovery
- [Debugging](/guide/debugging) — strace and gdb
- [Distributed Tracing](/guide/distributed-tracing) — Trace IDs and blame analysis
- [Time-Travel Debugging](/guide/time-travel) — Recording and replay
- [Monitoring](/guide/monitoring) — rnix top, heartbeat monitor, and supervisor trees
- [Security](/guide/security) — Immune system configuration
