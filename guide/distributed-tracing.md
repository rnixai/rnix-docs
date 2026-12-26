# Distributed Tracing

When several agents work together, traces show who started whom, how long each one took, and where the time and tokens went.

---

## Trace ID and Spans

Every process started from outside gets a **trace ID**, and all its child processes share it. A [compose](/guide/compose) run has one trace for all its agents.

Each process is one **span** in the trace. When the process ends, its span is stored with:

| Field | Description |
|-------|-------------|
| `trace_id` | ID of the trace (32 hexadecimal characters) |
| `span_id` / `parent_span_id` | This span and the one it was started from |
| `pid`, `name` | Process and its agent name |
| `start_time_ms`, `end_time_ms`, `duration_ms` | When it ran and for how long |
| `syscall_count`, `tokens_used` | Work done |
| `status` | `ok`, `error`, or `timeout` |

---

## Viewing Traces

Without an argument, `rnix trace` lists the traces:

```
$ rnix trace
TRACE ID                            SPANS    DURATION  ROOT
──────────────────────────────────────────────────────────────────────
4f1c2a9be07d4c5f8a3b6d2e91c07f54        3      10.50s  review-lead
```

With a trace ID, it shows the spans of that trace:

```
$ rnix trace 4f1c2a9be07d4c5f8a3b6d2e91c07f54
Trace: 4f1c2a9be07d4c5f8a3b6d2e91c07f54  |  3 spans  |  10.50s  |  3520 tokens

┌─ review-lead (PID 4)                   10.50s  1450 tok  ok
├─ doc-gen (PID 6)                        4.20s  1180 tok  ok
└─ checker (PID 7)                        4.50s  890 tok  ok
```

`--verbose` adds the span IDs, the number of syscalls, and the start time. `--json` prints the data for scripts.

Traces are read from disk (`traces/<trace-id>/spans.jsonl` in the data directory), so no daemon is needed. In the [dashboard](/guide/dashboard#trace-pane), press `7` to browse them.

---

## Blame Analysis

`rnix trace blame` shows what a slow or expensive run spent its time and tokens on:

```
$ rnix trace blame 4f1c2a9be07d4c5f8a3b6d2e91c07f54
Blame: 4f1c2a9be07d4c5f8a3b6d2e91c07f54  |  3 spans

── Critical Path (60.0% of total) ──────────────────────
→ review-lead (PID 4)                     10.50s   1450 tok
→ checker (PID 7)                         4.50s   890 tok
  Total: 6.30s / 10.50s

── Duration Hotspots ───────────────────────────────────
#1  review-lead (PID 4)               10.50s   100.0%
#2  checker (PID 7)                   4.50s   42.9%
#3  doc-gen (PID 6)                   4.20s   40.0%

── Token Hotspots ──────────────────────────────────────
#1  review-lead (PID 4)               1450 tok   41.2%
#2  doc-gen (PID 6)                   1180 tok   33.5%
#3  checker (PID 7)                   890 tok   25.3%
```

- **Critical Path** — the chain of processes that determined the total duration. `Total` counts the work on this path, without the time a parent only waited for its children. Speeding up anything outside the path does not make the run faster.
- **Duration Hotspots** and **Token Hotspots** — the spans that took the longest and used the most tokens.
- **Error Chains** — appears when spans failed. It follows the failure down to the process marked `[ROOT CAUSE]`.

---

## Context Memory Profiler

These two commands look inside a single process and need the daemon. The process must be running or not yet collected.

`rnix ctx-profile` shows what fills the context:

```
$ rnix ctx-profile 5
Ctx Profile: PID 5  |  CtxID 2  |  ~4039 tok / 8192 budget

── Classification ─────────────────────────────────────
Active              1777 tok   44.0%   5 msgs   ← referenced by current reasoning
Warm                 951 tok   23.5%   6 msgs   ← recently used
Cold                1311 tok   32.5%   9 msgs   ← not referenced
Leaked                 0 tok    0.0%   0 msgs   ← stale, not released

── Top Consumers ──────────────────────────────────────
#1  tool:read             2331 tok   57.7%
#2  system_prompt         1143 tok   28.3%
#3  assistant              522 tok   12.9%
#4  user                    43 tok    1.1%

── Suggestions ────────────────────────────────────────
• System prompt uses >25% of context; consider trimming
• Tool results dominate context; consider more concise tool outputs
```

**Leaked** counts large old tool results that are no longer used but still take up space.

`rnix ctx-growth` shows how the context grew step by step and estimates how many steps are left before it is full:

```
$ rnix ctx-growth 1
Context Growth: PID 1  |  4567/8192 tok  |  55.7% used
...
```

The alert in its output changes to `WARNING` when less than 20% remains, and to `CRITICAL` below 10%. Both commands accept `--json`.

---

## Related Documentation

- [Debugging](/guide/debugging) — strace and gdb interactive debugging
- [Time-Travel Debugging](/guide/time-travel) — Record and replay
- [Visual Dashboard](/guide/dashboard) — Browse traces interactively
- [Token Economy](/guide/token-economy) — Budget management
