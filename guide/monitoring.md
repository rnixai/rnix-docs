# Monitoring & Supervisor

Rnix shows what your agents are doing, warns when one gets stuck, and can restart background agents when they stop.

---

## rnix top — Real-Time Monitor

```bash
rnix top
```

The header shows the number of active processes, the tokens used, and how long the daemon has been running. Below it is one row per process:

| Column | Description |
|--------|-------------|
| PID / PPID | Process and parent process |
| STATE | Current state |
| AGENT | Agent name |
| TOKENS | Tokens used so far |
| ELAPSED | Running time |

| Key | Action |
|-----|--------|
| `↑`/`↓` or `k`/`j` | Select a process |
| `Enter` | Open the [dashboard](/guide/dashboard) for the process |
| `K` | Kill the process, without asking first |
| `q` | Quit |

The display refreshes twice per second. For a single snapshot, use `rnix ps`, or `rnix ps -a` to include finished processes.

---

## Heartbeat Monitor

A long LLM call and an agent that is stuck look the same from outside. The heartbeat monitor tells them apart: every 30 seconds it looks for running processes that have shown no activity for longer than their step timeout.

The monitor only observes. It writes log entries and events, but never stops a process.

### Stall Escalation Levels

Each further check without activity raises the level:

| Consecutive detections | `ACTION` | Meaning |
|------------------------|----------|---------|
| 1–2 | `warn` | The step takes unusually long |
| 3 | `cancel_step` | The step should probably be cancelled |
| 4 or more | `suspend` | The process should probably be suspended |

The names in the `ACTION` column are suggestions; nothing is carried out. To act yourself, suspend the process with `rnix suspend <pid>` or end it with `rnix kill <pid>`. When the process shows activity again, the counter goes back to zero.

Paused and suspended processes are not checked.

### Status

```
$ rnix heartbeat status
Heartbeat Monitor: running
Check Interval: 30s
Total Stalled Detected: 0

No stalled processes.
```

Stalled processes are listed in a table with PID, UUID, number of detections, time since the last heartbeat, and suggested action.

The dashboard shows stalls in the [Detail pane](/guide/dashboard#stall-display) and in the timeline. In `rnix strace` they appear as `HeartbeatMonitor` events with `ProcessStalled` or `ProcessRecovered`.

### Configuration

The step timeout is 5 minutes. Change it per agent in `agent.yaml`, for example for models that think for a long time:

```yaml
step_timeout: "10m"   # "0" turns off stall detection for this agent
```

The check interval is fixed.

### Script-Runner Heartbeats

A process running an [AgentShell](/guide/agentshell) script does not count as stalled while it waits for its child processes. It is reported only if it shows no activity and has no live child.

---

## Daemon Status

```
$ rnix daemon status
status:  running
version: ...
commit:  ...
built:   ...
socket:  /run/user/1000/rnix/rnix.sock
procs:   2 active / 5 total
providers:
  ...
```

The last section lists the providers with their health. If the daemon is not running, only `status: stopped` and the socket are shown. `rnix daemon start` and `rnix daemon stop` start and stop it; commands that run agents start it automatically.

---

## rnix log — Reasoning Logs

Follow what a running agent thinks and does:

```
$ rnix log 1
[rnix log] attached to PID 1
[  1.234] [think]  I need to look at the entry point first
[  1.301] [tool]   /dev/fs/main.go → package main ...
[  5.870] [output] The program has three parts ...
[rnix log] detached from PID 1 (process exited)
```

| Option | Description |
|--------|-------------|
| `--filter think` | Only one category: `think`, `tool`, or `output` |
| `--json` | One JSON object per line |

`rnix log` works only for running processes. For finished ones, use [`rnix strace`](/guide/debugging) or the [dashboard](/guide/dashboard).

---

## Token Budget Management

Limit what one agent may use in its `agent.yaml`:

```yaml
max_tokens: 50000
max_cost: 0.50      # US dollars
```

A process that reaches its limit is suspended, not lost. See [Token Economy](/guide/token-economy) for budgets in workflows and how to continue.

---

## Supervisor Trees

A supervisor starts a group of background agents together with the daemon and restarts them when they end, as in Erlang/OTP.

### Restart Strategies

| Strategy | When one child ends |
|----------|---------------------|
| `one_for_one` (default) | Restart only this child |
| `one_for_all` | Stop all children and restart them |
| `rest_for_one` | Restart this child and those listed after it |

### Configuration

Supervisors are defined in the global `~/.config/rnix/init.yaml`. The daemon reads the file when it starts; `rnix init` creates a template. An `init.yaml` in a project is not used.

```yaml
supervisors:
  - name: workers
    strategy: one_for_one
    max_restarts: 5
    max_window: 60s
    required: false
    children:
      - name: log-watcher
        intent: "Watch the build log and report new errors"
        agent: code-analyst
        restart: permanent
      - name: daily-report
        intent: "Summarize today's changes"
        provider: deepseek
        model: deepseek-flash
        restart: transient
```

| Field | Default | Description |
|-------|---------|-------------|
| `strategy` | `one_for_one` | See above |
| `max_restarts` | `3` | Restarts allowed within `max_window` |
| `max_window` | `60s` | Time window for counting restarts |
| `required` | `false` | `true`: the daemon does not start if this supervisor fails to start |
| `children[].restart` | `permanent` | See below |

| `restart` | Restarted |
|-----------|-----------|
| `permanent` | Always |
| `transient` | Only after a failure (non-zero exit code) |
| `temporary` | Never |

A child ends when its task is done, so a `permanent` child starts its task again each time. Use `transient` for tasks that should run only once.

### Supervisor Behavior

- The first restart happens immediately. After that, the wait grows from 1 second to at most 30 seconds.
- When there are more than `max_restarts` restarts within `max_window`, the supervisor gives up and ends all its children.
- Pausing a child yourself does not cause a restart. The supervisor continues to watch it after you resume it.
- In `rnix strace`, supervisors show the events `SupervisorStartChild`, `SupervisorChildExit`, `SupervisorRestart`, and `SupervisorShutdown`.

---

## Related Documentation

- [Dashboard](/guide/dashboard) — Visual monitoring with stall display
- [Process Resume](/guide/process-resume) — Pause/resume and process recovery
- [Debugging](/guide/debugging) — strace and gdb for deep inspection
- [Configuration](/guide/configuration) — All fields of init.yaml
- [Security](/guide/security) — Immune system anomaly detection
