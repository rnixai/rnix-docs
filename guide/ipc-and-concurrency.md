# IPC & Concurrency

Rnix agents work together as processes: a parent spawns children, output is piped from one process to the next, and signals control running processes. There is no direct agent-to-agent messaging and no shared memory between processes.

---

## Child Processes

The unit of concurrency is the **process**. Each process runs independently with its own PID, conversation context and FD table.

An agent starts a child with the `Agent` tool. The child's result is returned to the parent as the tool result, so the parent decides how to use it. Spawning can be nested up to 4 levels deep, and a child never gets more tool access than its parent.

To run several agents with declared dependencies, use [Compose](/guide/compose). To let the LLM break a goal into sub-tasks, use [intents](/guide/intent-system).

---

## Pipes

In AgentShell, `|` passes the result of one agent to the next:

```bash
spawn "Analyze code" --agent=analyst | spawn "Generate docs"
```

The second agent starts after the first one finishes. The first result is placed in front of its intent:

```
[PIPE_INPUT]
<result of the first agent>
[/PIPE_INPUT]

Generate docs
```

See [AgentShell](/guide/agentshell) for the full syntax.

---

## Signal System

Rnix has five signals:

| Signal | Value | Effect |
|--------|-------|--------|
| `SIGTERM` | 1 | Stop the process; if it has not exited after 10 seconds, it is killed |
| `SIGKILL` | 2 | Stop the process at once |
| `SIGINT` | 3 | Interrupt the process |
| `SIGPAUSE` | 4 | Suspend the process and its running descendants |
| `SIGRESUME` | 5 | Continue the process and its suspended descendants |

`rnix kill <pid>` sends `SIGTERM`.

### Pausing and Resuming

Pausing cancels the LLM request in flight, saves a checkpoint and moves the process to the Suspended state. Resuming continues after the last completed step.

| Action | How |
|--------|-----|
| Pause a process and its descendants | Dashboard `p` key, or the IPC method `pause_subtree` |
| Resume a process and its descendants | Dashboard `r` key, or the IPC method `resume_subtree` |
| Suspend a single process | `rnix suspend <pid>` |
| Resume by UUID | `rnix resume <uuid>` |

Suspended time does not count as elapsed time, and suspended processes are not checked for stalls. See [Process Resume](/guide/process-resume).

The IPC method `signal_tree` sends any signal to a process and all its descendants and returns the number of affected processes.

---

## Synchronous Wait

`rnix wait <pid>` blocks until a process reaches a terminal state and then propagates its exit code, giving external tooling a Unix `waitpid`-style join point for any process — not only ones it spawned. An already-finished process returns immediately from history. A `--timeout` bounds the wait (exiting with code 124 if it elapses; the process keeps running), and `--json` emits a machine-readable result. A suspended process has not finished, so the wait continues until it is resumed and ends.

See the [CLI Reference](/reference/cli) for full flags and output format.

## Attaching External Processes to the Tree

A process started from **outside** a running Rnix process — for example a shell script that shells out to `rnix` — has no parent in the process tree by default. The `--parent <pid>` spawn option (also settable via the `RNIX_PARENT_PID` environment variable) attaches such a process to the correct place in the tree, so the Dashboard shows accurate parent/child relationships and spawn-depth limits still apply.

This complements `rnix wait`: an outer script can spawn work with `--parent`, then `rnix wait` on the returned PID to join it synchronously.

---

## Related Documentation

- [Core Concepts](/guide/concepts) — Process model and VFS fundamentals
- [Compose Orchestration](/guide/compose) — Multi-agent DAG workflows
- [Architecture](/guide/architecture) — Kernel internals and process model
- [IPC Reference](/reference/ipc) — Protocol methods and message formats
