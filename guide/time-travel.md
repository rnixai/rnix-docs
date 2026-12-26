# Time-Travel Debugging

Record what an agent does, step through the recording forward and backward, and continue from any point in a new process.

---

## Overview

- **Record** — save the syscalls, LLM responses, and state changes of a running process
- **Replay** — move through the events in both directions. Nothing is executed again and no tokens are used
- **Fork** — continue from an earlier step in a new process, with an extra instruction if you like

Even without a recording, you can step through the reasoning steps of a process: Rnix saves these for every process.

---

## Recording

```bash
$ rnix record start 1
Recording started for PID 1 (record-id: 1-1709856000)

$ rnix record stop 1
Recording stopped for PID 1 (42 events captured)

$ rnix record list
```

A recording also ends when the process does. You can start and stop one with `R` in the [dashboard](/guide/dashboard) or with `record start` and `record stop` in [gdb](/guide/debugging), too.

`rnix record list` shows the recordings and, under **Step Sessions**, the processes whose reasoning steps can be replayed.

### Storage

Recordings are stored in the data directory (`~/.local/share/rnix` by default):

```
records/<record-id>/
├── metadata.json    # process, intent, times, number of events, status
└── events.jsonl     # the recorded events, one per line
```

A recording contains the arguments, results, and duration of syscalls, but only the model and token count of LLM responses. To see complete requests and responses, use [`rnix strace <pid> --raw`](/guide/debugging#raw-llm-io).

---

## Replay

```
$ rnix replay 1-1709856000
[replay] Loading record 1-1709856000...
[replay] PID: 1 | Intent: "Analyze code quality" | Events: 42 | Status: completed
[replay] Duration: 12s
[replay] Type 'help' for commands, 'quit' to exit

replay> next
[#001 +0.0s] syscall: Open("/dev/llm/claude") → 3 (1ms)
[1/42]
```

| Command | Description |
|---------|-------------|
| `next` / `n` | One event forward |
| `prev` / `p` | One event back |
| `goto <seq>` | Jump to an event |
| `list` / `l` | Show the events around the current position |
| `info` / `i` | Summary of the recording |
| `fork` | Continue from here in a new process |
| `quit` / `q` | Exit |

Replay does not need the daemon. `--verbose` shows all arguments and `--json` prints JSON. A process that is still being recorded cannot be replayed yet. For playback in the dashboard, use `rnix dashboard --load <record-id>`.

### Replaying Reasoning Steps

Pass a process UUID, or its beginning, instead of a record ID to step through the reasoning steps:

```bash
rnix replay <uuid>
```

The commands are the same. Each stop shows one step with its action, tool, tokens, and duration.

---

## Fork-Continue

`fork` starts a new process that continues after the last step that was finished at the current position. The original process is not changed. The daemon must be running.

```
replay> goto 30
...
replay> fork
[fork] Original: PID 1 (UUID ...)
[fork] Intent: "Analyze code quality"
[fork] Continues after step 5
...
fork> append Focus on error handling this time
fork> continue
[fork] New process: PID 12 (UUID ...), continuing from step 5
[fork] Use 'rnix ps' to check status, 'rnix strace 12' to trace.
```

| Command | Description |
|---------|-------------|
| `append <msg>` | Add a user message for the new process |
| `show` | Show what will be forked |
| `continue` / `go` | Start the new process |
| `cancel` | Return to replay |

Without a replay session, `rnix resume --fork <uuid> --from-step <n>` does the same. See [Process Resume](/guide/process-resume#truncated-fork).

---

## Use Cases

- **Find where a run went wrong** — go to the last event and step back with `prev` to the first wrong decision.
- **Try another direction** — fork before that decision, append a hint, and compare the two results.
- **Save tokens** — repeat only the end of a long run instead of starting over.

---

## Related Documentation

- [Debugging (strace & gdb)](/guide/debugging) — Real-time debugging
- [Distributed Tracing](/guide/distributed-tracing) — Cross-process trace analysis
- [Visual Dashboard](/guide/dashboard) — Playback of recordings
