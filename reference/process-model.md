## 7. Process Model Reference

### 7.1 ProcessState State Machine

```
Created ──Start()──→ Running ──Terminate()──→ Zombie ──Reap()──→ Dead
                      │   ▲                                       ▲
              suspend ▼   │ resume                                │
                     Suspended ───────────── kill ────────────────┘
```

| Constant | Value | String Representation | Description |
|------|-----|---------|------|
| `StateCreated` | `0` | `"created"` | Process object allocated, reasoning not started |
| `StateRunning` | `1` | `"running"` | Reasoning loop executing |
| `StateZombie` | `2` | `"zombie"` | Reasoning finished, awaiting resource reclamation |
| `StateDead` | `3` | `"dead"` | All resources released |
| `StateSuspended` | `4` | `"suspended"` | Reasoning stopped with progress saved (paused, limit reached, or daemon shutdown); resumable |

### 7.2 State Transition Rules

**Valid Transitions:**

| Source State | Target State | Trigger Condition |
|---------|---------|---------|
| Created | Running | `Start()` — reasoning goroutine starts |
| Running | Zombie | `Terminate()` — completed/error/timeout/Kill |
| Running | Suspended | Paused by the user, a limit was reached, or the daemon is shutting down (see 7.6) |
| Suspended | Running | Resume — a new reasoning goroutine continues after the last completed step |
| Suspended | Dead | A termination signal; there is no goroutine to wait for, so Zombie is skipped |
| Zombie | Dead | `Reap()` — end of the spawn stream, a `Wait` call, or the auto-reaper |

**Invalid Transitions:** All other combinations are invalid. Attempting an invalid transition returns `*SyscallError` (`INTERNAL`).

`StateDead` is a frozen state rather than a terminal one — its on-disk data remains resumable until garbage-collected (see [Process Resumption](/guide/process-resume)).

### 7.3 ExitStatus Structure

```go
type ExitStatus struct {
    Code   int    // 0 = normal exit, non-zero = abnormal
    Reason string // Human-readable exit reason
    Result string // Final output of the process
    Err    error  // Underlying error (nil on normal exit)
}
```

**Common Exit Reasons:**

| Code | Reason | Description |
|------|--------|------|
| `0` | `"completed"` | Normal completion |
| `1` | `"completed_with_N_failed_children"` | Completed, but N child processes failed |
| `1` | `"unexpected exit"` | Unexpected exit |
| `1` | `"max steps exceeded"` | Exceeded maximum reasoning steps |
| `1` | `"interrupted"` | The daemon ended before the process could record its result |
| `1` | `"context cancelled"` | Stopped by a signal |
| `1` | `"SIGTERM while suspended"` | Killed while suspended (the signal name varies) |
| `1` | Error description | Error during reasoning |
| `2` | `"max_turns_reached"` | The LLM driver reached its turn limit |
| `2` | `"suspended: <reason>"` | Suspended, e.g. `suspended: budget_exhausted` |
| `3` | `"suspended: context_full"` | Suspended because the context is full |

### 7.4 Resource Release Order

`reapProcess` performs resource release in the following strict order (idempotency guaranteed via `sync.Once`):

| Step | Operation | Description |
|------|------|------|
| 1 | `handleOrphanChildren` | Running and Suspended children are reparented to PID 0; Zombie children are queued for reaping |
| 2 | `Cancel()` | Cancel process context (idempotent) |
| 3 | `wg.Wait()` | Wait for reasoning goroutine to complete (goroutine internally defers `CloseAll` to close all FDs) |
| 4 | Close record writers | Finish `steps.jsonl`, `events.jsonl` and `raw.jsonl`, write `process-meta.json` |
| 5 | `close(DebugChan)`, `close(LogChan)` | Set each field to `nil` first (under lock), then close the channel |
| 6 | `CtxFree(CtxID)` | Save `ctx-profile.json`, then release context space |
| 7 | `Reap()` | State transition Zombie -> Dead |
| 8 | Persist `proc-info.json` | Final process information, used by the history |

A Dead process stays in the process table for 60 seconds and is then only available from the history. Zombies that nobody waits for are reaped automatically.

### 7.5 Signal Definitions

| Constant | Value | Description |
|------|-----|------|
| `SIGTERM` | `1` | Graceful shutdown: cancels the process; if it has not exited after 10 seconds, the kernel escalates to `SIGKILL` |
| `SIGKILL` | `2` | Force kill |
| `SIGINT` | `3` | Interrupt signal |
| `SIGPAUSE` | `4` | Suspend the process and its running descendants |
| `SIGRESUME` | `5` | Continue the process and its suspended descendants |

Sending a termination signal to a Zombie or Dead process has no effect. A Suspended process goes directly to Dead with exit code 1.

**SignalTree:** `SignalTree(pid, signal)` delivers a signal to the target process and all its living descendants, skipping zombie/dead processes, and returns the number of affected processes. It is available as the IPC method `signal_tree`.

### 7.6 Suspended State

Suspending cancels the LLM request in flight, waits for the reasoning goroutine to exit, saves a checkpoint and moves the process to `StateSuspended`.

| Field | Type | Description |
|-------|------|-------------|
| `SuspendReason` | `string` | Why the process is suspended; empty while running |
| `pausedAt` | `time.Time` | When the suspension started; zero when not suspended |

| `SuspendReason` | Cause |
|-------|-------------|
| `user_paused` | `SIGPAUSE`: dashboard `p` key or the IPC method `pause_subtree` |
| `user_suspended` | `rnix suspend <pid>` |
| `budget_exhausted` | `max_tokens` or `max_cost` reached |
| `context_full` | The context is full and compaction did not free enough space |
| `loop_detected` | The same action kept returning the same result |
| `quota_exhausted` | The provider's quota is used up |
| `daemon_shutdown` | The daemon stopped; the next daemon resumes the process automatically |

**Key behaviors:**

- **Elapsed time freezing**: Elapsed time stops while a process is suspended, and suspended time is not counted after it resumes.
- **Heartbeat monitor**: Only Running processes are monitored, so a suspended process is never reported as stalled.
- **Subtrees**: Descendants that are already suspended, zombie or dead are skipped.
- **Display**: The dashboard tree shows `🟡` (or `[S]` in ASCII mode); `rnix ps` shows `suspended`.
