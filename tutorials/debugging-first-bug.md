# Tutorial 2: Debugging Your First Bug

This tutorial walks you through the Rnix debugging workflow: intentionally introducing a bug, using `rnix strace` to locate the problem, then fixing and verifying the fix.

---

## Prerequisites

- Completed [Tutorial 1: Writing Your First Skill](/tutorials/writing-first-skill) (familiar with creating Skills and Agents)
- Working in the `rnix-tutorial/` project from Tutorial 1 (with DeepSeek provider configured). Any process data left from Tutorial 1 does not affect this tutorial

---

## What You Will Learn

1. How to see an agent's syscalls with `rnix strace`
2. How to compare what a process was allowed to do with what it did
3. Common error codes and what they mean

---

## Step 1: Prepare a Buggy Skill

We create a new Skill with a permission bug: it needs to run shell commands (`wc -l` to count lines, `md5sum` to compute a checksum), but `allowed-tools` does not list the tool for that, `Bash`.

### Create the Buggy Skill

Create `.rnix/skills/line-counter/SKILL.md`:

```markdown
---
name: line-counter
description: >
  Count the number of lines in a code file and compute its checksum.
  Requires filesystem and Shell access.
allowed-tools: Read
metadata:
  author: my-team
  version: "1.0"
  tags: "code, metrics"
---

# Line Counter

## Important Constraints

- You MUST use the Bash tool for all counting and checksum work
- Do NOT count lines manually by reading file content
- Do NOT compute checksums manually — all data must come from actual shell command output

## Workflow

1. Read the user-specified file with Read to confirm it exists
2. Run `wc -l` with Bash to count the lines
3. Run `md5sum` with Bash to compute the file checksum
4. Output the filename, line count, and MD5 checksum

## Tool Usage Guide

### Read
Used to verify that the target file exists.

### Bash
Used to run `wc -l` to count lines and `md5sum` to compute the checksum.
```

Notice where the bug is: the Skill body asks for `Bash`, but `allowed-tools` lists **only** `Read`. The agent cannot work around this, because an MD5 checksum can only be obtained by running a command.

### Create an Agent That Uses This Skill

Create `.rnix/agents/counter/agent.yaml`:

```yaml
name: counter
description: "An agent that counts lines of code"
models:
  provider: deepseek
  preferred: deepseek-flash
skills:
  - line-counter
```

### Write instructions.md

Create `.rnix/agents/counter/instructions.md` — the Agent's system prompt:

```markdown
# Counter Agent

You are a file statistics expert. Your job is to count lines and compute checksums for user-specified code files using shell commands.

## Working Principles

- You must use the `wc -l` command to count lines
- You must use the `md5sum` command to compute the file checksum
- Do not count lines or compute checksums manually by reading file content
- Output results in English
```

### Run and Observe the Failure

```bash
rnix -i "Count the lines in src/server.go" --agent=counter
```

The agent finishes, but without the line count and the checksum. Its answer says, in its own words, that it cannot run commands. The last line may even report success:

```
[kernel] PID 2 exited(0) | deepseek/deepseek-flash | tokens: ... | elapsed: ...
```

From the point of view of Rnix nothing went wrong: the agent did what it could with the tools it had. Let's use `strace` to find out why `Bash` was not among them.

---

## Step 2: Locate the Problem with rnix strace

`rnix strace` shows every system call of a process, just like Unix `strace`. It works while the process is running and afterwards, so there is no need to run the agent again.

### Trace the Process

Use the PID from the last line of the output (here 2):

```bash
rnix strace 2
```

### Analyze the strace Output

The interesting lines, shortened (your PIDs, times, and sizes will differ):

```
[strace] attached to PID 2
[  0.001s] Spawn(agent="counter", allowed_devices=[/dev/fs], intent="Count the lines in src/server.go", skills=[line-counter]) → 2    ...
...
[  2.310s] Open(flags=0, path="/dev/fs/src/server.go") → 4    ...
[  2.311s] Read(...) → ...
[  2.311s] Close(fd=4) → <nil>    ...
...
[strace] detached from PID 2 (process exited)
```

### Interpreting the Key Information

Two things stand out:

| Observation | Meaning |
|-------------|---------|
| `allowed_devices=[/dev/fs]` in the `Spawn` line | The process may only use the file system. `/dev/shell`, the device behind the `Bash` tool, is missing |
| No `Open` of `/dev/shell` anywhere | The agent never ran a command |

The diagnosis is clear: **`Bash` is not in the Skill's `allowed-tools`, so Rnix did not offer it to the agent.**

Sometimes a model calls a tool that it was not offered. Rnix rejects the call and the trace shows it as an error, in red or, without color, marked with `[ERR]`:

```
[ERR] [  4.120s] ReasonStep(action="permission_denied", step=2, tool="Bash") → err(error: unknown tool Bash)    ...
```

### Reading a Trace Line

Each line shows:

- **Timestamp** — time since the process started
- **Syscall** — its name, such as Spawn, Open, Read, Write, or Close
- **Arguments** — such as path, fd, and flags
- **Result** — the return value after `→`, or `err(...)` for a failure
- **Duration** — how long the call took

---

## Step 3: Fix the Bug and Verify

### The Fix

Add `Bash` to `allowed-tools` in `.rnix/skills/line-counter/SKILL.md`.

Before:
```yaml
allowed-tools: Read
```

After:
```yaml
allowed-tools: Read Bash
```

### Run Again

```bash
rnix -i "Count the lines in src/server.go" --agent=counter
```

This time the answer contains the line count (24) and the MD5 checksum.

### Confirm the Fix with strace

```bash
rnix strace 3
```

```
[  0.001s] Spawn(agent="counter", allowed_devices=[/dev/fs /dev/shell], intent="Count the lines in src/server.go", skills=[line-counter]) → 3    ...
...
[  4.205s] Open(flags=2, path="/dev/shell") → 4    ...
[  4.212s] Write(fd=4, size=...) → <nil>    ...
[  4.212s] Read(...) → ...
[  4.212s] Close(fd=4) → <nil>    ...
...
```

`/dev/shell` is now allowed, and the agent uses it to run the commands.

---

## Additional Debugging Tips

### rnix ps — View Process Status

```bash
rnix ps       # active processes
rnix ps -a    # including finished ones
```

Shows PID, state, skills, tokens, and time of each process.

### rnix log — View Categorized Logs

```bash
rnix log <pid>
```

Follows the reasoning of a running agent, divided into thinking, tools, and output. While `strace` shows single operations, `log` shows what the agent is thinking.

### rnix top — Real-Time Monitoring

```bash
rnix top
```

Live overview of all processes with their state and token usage. Press `Enter` to open the [dashboard](/guide/dashboard) for the selected process.

### Common Error Codes

| Error Code | Meaning | Common Causes |
|------------|---------|---------------|
| `PERMISSION` | Not permitted | The Skill's `allowed-tools` does not cover the device, or the path is outside the project |
| `NOT_FOUND` | Not found | Wrong file path, process no longer exists |
| `TIMEOUT` | Took too long | Slow LLM response or external command |
| `DRIVER` | Driver error | The LLM provider or a tool returned an error |
| `INTERNAL` | Internal error | Unexpected failure inside Rnix |

---

## Next Steps

- [Tutorial 3: Composing a Multi-Agent Workflow](/tutorials/composing-multi-agent-workflow) — Learn to orchestrate multiple agents with Compose and pipes
- [Tutorial 1: Writing Your First Skill](/tutorials/writing-first-skill) — Review the Skill and Agent creation workflow

## Related Documentation

- [Core Concepts: System Calls](/guide/concepts) — Processes, devices, and syscalls
- [Reference: rnix strace](/reference/cli) — All options of the command
- [Reference: Error Handling](/reference/errors) — All error codes
