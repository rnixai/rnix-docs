# AgentShell Scripting

AgentShell is the scripting language of Rnix for agent workflows: pipes, variables, conditions, loops, functions, and parallel execution.

---

## Quick Examples

```bash
# Chain agents
spawn "Analyze ./src/main.go" --agent=analyst | spawn "Write documentation from the analysis"

# Keep a result and act on it
check = spawn "Check the code quality of ./src" --agent=analyst
if $check.exitcode == 0
  spawn "Write a report from this: $check"
else
  spawn "Find out why the check failed"
end

# Run agents at the same time
parallel
  spawn "Analyze the frontend" --agent=analyst
  spawn "Analyze the backend" --agent=analyst
end
```

A single statement or pipeline also works without a file:

```bash
rnix -i 'spawn "Analyze ./src" | spawn "Write documentation"'
```

---

## spawn

`spawn "<intent>"` starts an agent and waits for it. Flags are written with `=`:

| Flag | Description |
|------|-------------|
| `--agent=<name>` | Agent definition |
| `--model=<name>`, `--provider=<name>` | Model and provider |
| `--fallback-model=<name>`, `--fallback-provider=<name>` | Used when the first one is not available |
| `--effort=<level>` | Reasoning effort, passed on to the provider |
| `--tools=<A,B>` | The only tools the agent may use, for example `--tools=Read,Grep`. Sub-agents inherit the limit. CLI providers are not bound by it |
| `--result-last-line` | Keep only the last line of the answer that is not empty |

Quote values that contain spaces: `--model="my model"`.

### Keeping the Result

With `name = spawn ...` the script goes on even if the agent fails, so check the exit code:

| Expression | Value |
|------------|-------|
| `$name`, `${name}`, `$name.result` | The answer |
| `$name.exitcode` | `0` if the agent succeeded |

Inside of strings, write the last two with braces: `${name.exitcode}`.

### When an Agent Fails

A failed `spawn` or pipeline **without** a variable ends the script, also inside of loops, functions, and sourced files. `on-error` runs another agent instead; the script goes on if that one succeeds:

```bash
spawn "Run the migration" on-error spawn "Undo the migration and explain what went wrong"
```

---

## Pipes

```bash
spawn "Analyze ./src" | spawn "Write documentation" | spawn "Check the text"
```

Each agent gets the result of the one before it in front of its intent:

```
[PIPE_INPUT]
<result of the previous agent>
[/PIPE_INPUT]

<intent of this agent>
```

If an agent fails, the ones after it do not run.

---

## Variables

```bash
export TARGET=./src/main.go
export MODEL="haiku"
spawn "Analyze ${TARGET} for security problems" --model=$MODEL
```

- Write `export NAME=value` without spaces around `=`. The variables of your shell are available as well.
- `$NAME` and `${NAME}` work in intents and flag values. Use `\$` for a literal dollar sign.
- An undefined variable in a `spawn` is an error.

---

## Control Structures

Blocks end with `end`. Conditions compare with `==` or `!=` and have a variable on the left. Quote the right side if it contains spaces. There is no arithmetic and no `break`.

### if / else

```bash
review = spawn "Review ./src. Answer PASS or FAIL in the last line" --result-last-line
if $review == PASS
  spawn "Write the release notes"
else
  spawn "Fix the problems in ./src"
end
```

### for

```bash
files = ["main.go", "server.go", "handler.go"]
for file in $files
  spawn "Analyze ./src/${file}" --agent=analyst
end

for lang in en de fr
  spawn "Translate README.md to ${lang}"
end
```

### while

```bash
export STATUS=PENDING
while $STATUS != DONE
  check = spawn "Is the deployment finished? Answer DONE or PENDING in the last line" --result-last-line
  export STATUS=$check
  sleep 30s
end
```

A `while` loop ends with an error after 10,000 rounds.

---

## Functions

```bash
fn analyze(target, focus)
  report = spawn "Analyze ${target}, focus on ${focus}" --agent=analyst
  return $report
end

security = analyze("./src/main.go", "security")
spawn "Summarize: ${security}"
```

Define functions at the top level of a file. Inside of them, `return` hands back a value.

---

## Arrays and Maps

```bash
files = ["main.go", "server.go"]
append($files, "utils.go")
files[0] = "cmd/main.go"
count = len($files)
spawn "Start with ${files[0]}, one of ${count} files"

config = {model: "haiku", focus: "performance"}
config.focus = "security"
names = keys($config)
spawn "Analyze ./src, focus on ${config.focus}" --model=${config.model}
```

| Function | Result |
|----------|--------|
| `len($x)` | Number of items, or of characters in a string |
| `append($array, value)` | Adds an item |
| `keys($map)` | The keys as an array |

---

## Parallel Execution

```bash
parallel
  front = spawn "Analyze the frontend"
  back = spawn "Analyze the backend" on-error spawn "Summarize what is known about the backend"
  spawn "Collect the numbers" | spawn "Draw a table from them"
end
spawn "Compare. Frontend: ${front} Backend: ${back}"
```

A `parallel` block may contain only `spawn` and pipelines. The script goes on when all of them are done. If one without a variable failed, the rest of the script still runs, but the script fails in the end.

---

## Built-in Commands

| Command | Description |
|---------|-------------|
| `wait <pid>` | Wait for a process |
| `sleep <duration>` | Pause, for example `sleep 5s` or `sleep 2m` |
| `exit <code>` | End the script. A code other than 0 means failure |
| `source <file>` | Run another script here |

---

## Script Files

```bash
#!/usr/bin/env -S rnix run
# review.ash

analysis = spawn "Analyze ${RNIX_ARG_0}" --agent=analyst
if $analysis.exitcode != 0
  exit 1
end
spawn "Write improvements for this analysis: ${analysis}" | spawn "Check the text for mistakes"
```

```bash
rnix run review.ash ./src/main.go

chmod +x review.ash
./review.ash ./src/main.go
```

The arguments are in `RNIX_ARG_0`, `RNIX_ARG_1`, … and all together in `RNIX_ARGS`. `RNIX_SCRIPT_FILE` and `RNIX_SCRIPT_DIR` tell where the script is.

Ctrl+C pauses a script. Rnix then prints the command to continue it, `rnix resume <uuid>`.

### Splitting Scripts

```bash
# lib/helpers.ash
fn analyze(target)
  report = spawn "Analyze ${target}" --agent=analyst
  return $report
end
```

```bash
# main.ash
source "lib/helpers.ash"
report = analyze("./src/main.go")
spawn "Write a summary of ${report}"
```

Relative paths start at the directory of the file that contains the `source` line. Variables are shared between the files.

---

## Related Documentation

- [Compose Orchestration](/guide/compose) — Workflows in YAML
- [Intent System](/guide/intent-system) — Let an LLM plan the sub-tasks
- [Agents & Skills](/guide/agents-and-skills) — Agent configuration
- [Reference Manual](/reference/) — Complete CLI command reference
