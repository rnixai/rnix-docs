# Tutorial 1: Writing Your First Skill

This tutorial walks you through creating a Rnix Skill and an Agent that references it from scratch, then running it to observe the complete execution flow.

---

## Prerequisites

- Rnix is installed and operational (see [Quick Start Guide](/guide/quick-start))
- An LLM provider is configured (this tutorial uses DeepSeek — see [LLM Providers](/guide/llm-providers))
- Basic familiarity with Rnix concepts such as processes, VFS, and Skills (see [Core Concepts](/guide/concepts))

---

## What You Will Learn

1. The file structure of a Skill and how to write a `SKILL.md`
2. How an Agent references a Skill to gain capabilities
3. How to run an Agent and observe the Skill execution process

---

## Step 0: Set Up the Example Project

All tutorials use a shared example project. Create it once and reuse across Tutorial 1–4.

```bash
mkdir rnix-tutorial && cd rnix-tutorial
rnix init
```

Configure the LLM provider in `.rnix/providers.yaml`:

```yaml
version: "1"
default_provider: deepseek

providers:
  - name: deepseek
    driver: openai
    base_url: https://api.deepseek.com
    api_key_env: DEEPSEEK_API_KEY
    default_model: deepseek-flash
```

Create a sample source file for agents to analyze:

```bash
mkdir -p src
cat > src/server.go << 'EOF'
package main

import (
    "fmt"
    "net/http"
    "os/exec"
)

func handler(w http.ResponseWriter, r *http.Request) {
    name := r.URL.Query().Get("name")
    fmt.Fprintf(w, "Hello, %s!", name)
}

func runCommand(w http.ResponseWriter, r *http.Request) {
    cmd := r.URL.Query().Get("cmd")
    out, _ := exec.Command("sh", "-c", cmd).Output()
    w.Write(out)
}

func main() {
    http.HandleFunc("/hello", handler)
    http.HandleFunc("/run", runCommand)
    http.ListenAndServe(":8080", nil)
}
EOF
```

Make sure `DEEPSEEK_API_KEY` is set in your environment:

```bash
export DEEPSEEK_API_KEY="your-key-here"
```

---

## Step 1: Create a SKILL.md

A Skill represents "procedural knowledge" in Rnix -- it tells an agent **how to do something**. Each Skill is a directory whose core file is `SKILL.md`.

### Create the Skill Directory

Create a new Skill directory under your project's `.rnix/skills/` directory:

```bash
mkdir -p .rnix/skills/code-summarizer
```

### Write the SKILL.md

Create `.rnix/skills/code-summarizer/SKILL.md` with the following content:

```markdown
---
name: code-summarizer
description: >
  Reads source code files and generates concise summaries. Useful for quickly understanding the purpose and structure of a code file.
allowed-tools: Read Glob Grep
metadata:
  author: my-team
  version: "1.0"
---

# Code Summarizer

## When to Use

Use this Skill when a user needs to quickly understand the purpose, structure, and key interfaces of a code file.

## Workflow

1. Read the user-specified source code file with Read
2. Analyze the code structure: package name, imports, exported types, function signatures
3. Generate a concise summary including file purpose, core types, and key functions

## Tool Usage Guide

- **Read**: read the user-specified file to obtain the full source code
- **Glob** and **Grep**: if additional context is needed, find related files in the same directory

## Output Format

The summary should include the following sections:
- **File Purpose**: A one-sentence description of the file's core responsibility
- **Core Types**: List of primary structs/interfaces and their roles
- **Key Functions**: List of important exported functions with their signatures
- **Dependencies**: List of major external package dependencies
```

### Anatomy of a SKILL.md

A `SKILL.md` consists of two parts:

**Frontmatter (YAML Header)**:

| Field | Description |
|-------|-------------|
| `name` | Unique identifier for the Skill; use the name of the directory |
| `description` | What the Skill does and when to use it (required) |
| `allowed-tools` | The tools the Skill needs, separated by spaces |
| `metadata` | Free-form information such as author and version; Rnix does not use it |

**Body (Markdown Content)**: Detailed instructions for the Skill, injected into the agent's system prompt during the activation phase.

### allowed-tools and VFS Path Mapping

The `allowed-tools` field determines which tools an agent with this Skill may use. If an agent has several Skills, it may use the tools of all of them. Behind each tool is a VFS device:

| Tools | VFS Device | Capability |
|-------|------------|------------|
| `Read`, `Glob`, `Grep` | `/dev/fs` | Read and search files |
| `Write`, `Edit` | `/dev/fs` | Change files |
| `Bash` | `/dev/shell` | Execute shell commands |

Our `code-summarizer` only needs to read files, so it declares `Read`, `Glob` and `Grep`. An attempt to call `Write` or `Bash` is denied.

### Progressive Loading Strategy

Rnix loads Skills in two phases to save tokens:

1. **Discovery Phase** -- Only the frontmatter is read, to list Skills and to decide whether one matches a task
2. **Activation Phase** -- The full body is read and added to the system prompt

An agent that lists a Skill in `agent.yaml`, like the one in the next step, always activates it. The default agent picks Skills by the words in `name` and `description`, so write a precise `description`.

---

## Step 2: Create an Agent That References the Skill

An Agent is an "identity definition" -- it defines the agent's role, preferred model, and referenced Skills.

### Create the Agent Directory

```bash
mkdir -p .rnix/agents/summarizer
```

### Write agent.yaml

Create `.rnix/agents/summarizer/agent.yaml`:

```yaml
name: summarizer
description: "An agent that reads code files and generates structured summaries"
models:
  provider: deepseek
  preferred: deepseek-flash
skills:
  - code-summarizer
```

**Field Descriptions:**

| Field | Description |
|-------|-------------|
| `name` | Unique identifier for the Agent |
| `description` | Short description of the Agent |
| `models.provider` | LLM provider (a provider `name` from `providers.yaml`) |
| `models.preferred` | Preferred model |
| `models.fallback` | Fallback model (optional) |
| `skills` | List of referenced Skills (the names of their directories) |

### Write instructions.md

Create `.rnix/agents/summarizer/instructions.md` -- the Agent's system prompt:

```markdown
# Summarizer Agent

You are a code summarization expert. Your job is to read user-specified code files and generate structured summary reports.

## Working Principles

- Summaries should be concise -- no more than 200 words per file
- Focus on exported types and functions (the public API)
- If a file is too long (> 500 lines), provide an overview of the overall structure first, then detail the key sections
- Output summaries in English
```

### The Four-Layer Capability Model

At this point, you have built the Rnix capability hierarchy:

```
Process (runtime instance)
  └── Agent (identity: summarizer)
        └── Skill (capability: code-summarizer)
              └── Tools (Read, Glob, Grep → /dev/fs)
```

- **Process** is a runtime instance -- each `rnix -i` invocation creates one
- **Agent** defines "who I am" -- the role and model preferences
- **Skill** defines "what I can do" -- knowledge and tool permissions
- **Tools** do the actual work, through VFS devices

---

## Step 3: Run the Skill

### Launch the Agent

Use the `--agent` flag to specify the Agent you just created:

```bash
rnix -i "Summarize the code structure of src/server.go" --agent=summarizer
```

You should see output similar to the following (the agent's answer will differ):

```
[kernel] spawning PID 1 (uuid: …5b2c9e, deepseek/deepseek-flash)...
[agent/1] step 1: /dev/fs → package main  import (     "fmt"     "net/http"     "os/exec...
══ Result ══════════════════════════════════════════════════════════════════════
  ## Summary: src/server.go

  **File Purpose:** HTTP server with two endpoints: a greeting and a command runner.

  **Key Functions:**
  - handler(w, r) — Handles /hello requests, reads the "name" query parameter
  - runCommand(w, r) — Handles /run requests, executes shell commands
  - main() — Registers the handlers and starts the server on :8080
════════════════════════════════════════════════════════════════════════════════
[kernel] PID 1 exited(0) | deepseek/deepseek-flash | tokens: 1240 | elapsed: 3.2s
```

Every tool call is shown as a step. The last line has the exit code, the provider and model, the tokens and the time.

### View Process Status

While the agent is running, `rnix ps` shows it in the process list. Add `-a` to include finished processes:

```bash
rnix ps -a
```

Example output:

```
  PID   UUID      STATE       SKILL                     TOKENS   ACTIVE           ELAPSED
─────   ───────   ─────────   ───────────────   ──────────────   ─────────────   ────────
    1   …5b2c9e   dead        code-summarizer            1,240   —                   3.2s

0 active, 1 dead, 1 total
```

About a minute after the process has ended, its PID is released and shown as `—`. The UUID stays.

### Use strace to View Syscall Traces

`rnix strace` shows the system calls of an agent, such as Open, Read and Write. For a running process it follows them live; for a finished one it shows the recorded calls:

```bash
rnix strace 1
```

Example output (shortened):

```
[  0.001s] CtxAlloc(size=0) → 1    0µs
[  0.001s] Open(flags=2, path="/dev/llm/deepseek") → 3    12µs  ← LLM call
[  0.002s] ConfigResolve(provider=deepseek [agent], model=deepseek-flash [agent])    0µs
[  0.002s] Spawn(agent="summarizer", allowed_devices=[/dev/fs], intent="Summarize the code structure of src/server.go", skills=[code-summarizer]) → 1    1ms
[  1.410s] Write(fd=3, model="deepseek-flash", reasoning_effort="", size=5120) → <nil>    1.40s  ← slow op
[  1.415s] Open(flags=0, path="/dev/fs/src/server.go") → 4    20µs
[  1.415s] Read(fd=4, length=1048576) → 500    90µs
[  1.415s] Close(fd=4) → <nil>    1µs
[  3.190s] Write(fd=3, model="deepseek-flash", reasoning_effort="", size=6010) → <nil>    1.77s  ← slow op
```

What the output tells you:
1. The LLM is a device too: `/dev/llm/deepseek` is opened once and stays open as fd 3
2. `ConfigResolve` shows which provider and model are used and where the choice came from, here the agent
3. `Spawn` lists the Skills of the process and the devices behind its tools
4. The first Write to fd 3 sends the request to the LLM and waits for the answer. The LLM asks for the target file, which is read through `/dev/fs`; the second Write sends the file's content back
5. The result of the file's Read is its size in **bytes**, not the content

---

## Complete Runnable Example

### File Listing

Create the following file structure:

```
.rnix/
├── agents/
│   └── summarizer/
│       ├── agent.yaml
│       └── instructions.md
└── skills/
    └── code-summarizer/
        └── SKILL.md
```

**`.rnix/skills/code-summarizer/SKILL.md`**:

```markdown
---
name: code-summarizer
description: >
  Reads source code files and generates concise summaries. Useful for quickly understanding the purpose and structure of a code file.
allowed-tools: Read Glob Grep
metadata:
  author: my-team
  version: "1.0"
---

# Code Summarizer

## When to Use

Use this Skill when a user needs to quickly understand the purpose, structure, and key interfaces of a code file.

## Workflow

1. Read the user-specified source code file with Read
2. Analyze the code structure: package name, imports, exported types, function signatures
3. Generate a concise summary

## Tool Usage Guide

Use Read for the target file, Glob and Grep to find related files.

## Output Format

- **File Purpose**: One-sentence description
- **Core Types**: Primary structs/interfaces
- **Key Functions**: Important exported function signatures
```

**`.rnix/agents/summarizer/agent.yaml`**:

```yaml
name: summarizer
description: "An agent that reads code files and generates structured summaries"
models:
  provider: deepseek
  preferred: deepseek-flash
skills:
  - code-summarizer
```

**`.rnix/agents/summarizer/instructions.md`**:

```markdown
# Summarizer Agent

You are a code summarization expert. Read user-specified code files and generate structured summary reports.

- Summaries should be concise -- no more than 200 words
- Focus on exported types and functions
- Output in English
```

### Run Command

```bash
rnix -i "Summarize the code structure of src/server.go" --agent=summarizer
```

### Expected Output

The agent reads `src/server.go` and outputs a structured code summary report. The last line shows `deepseek/deepseek-flash` as the provider and model.

---

## Troubleshooting

### Skill Not Found

**Symptom:** The process does not start; the error contains `failed to load skill "code-summarizer" referenced by agent "summarizer"` and the directories that were searched

**Cause:** There is no directory of that name in the Skill directories, or its `SKILL.md` is invalid.

**Solution:** Verify that `.rnix/skills/code-summarizer/SKILL.md` exists and that the directory name matches `skills` in `agent.yaml`. `rnix skill list` shows the Skills that Rnix finds, with warnings about invalid ones.

### Agent Loading Failure

**Symptom:** Error `agent directory not found: summarizer`

**Cause:** The Agent directory name does not match the `--agent=summarizer` parameter, or you are not inside the project.

**Solution:** Verify that the directory is `.rnix/agents/summarizer/` and that it contains both `agent.yaml` and `instructions.md`.

### Tool Not Allowed

**Symptom:** The agent reports, or `rnix strace` shows, `permission denied: tool "Bash" is not in this process's allowed tools [Glob Grep Read]`

**Cause:** The agent tried a tool that no Skill of the agent declares.

**Solution:** If the agent needs the tool, add it to `allowed-tools` in `SKILL.md`. See [Tutorial 2: Debugging Your First Bug](debugging-first-bug.md) for details.

### No Known Tool

**Symptom:** The process does not start; the error contains `declares allowed tools [...] but none is a known tool name`

**Cause:** Every name in `allowed-tools` is misspelled or unknown.

**Solution:** Use the exact tool names, such as `Read`, `Grep` or `Bash`.

### SKILL.md Format Error

**Symptom:** `SKILL.md must start with ---`, `SKILL.md missing closing ---`, or a YAML parsing error

**Cause:** Incorrect frontmatter format (missing `---` delimiters, indentation errors, etc.).

**Solution:** Ensure that the frontmatter at the top of SKILL.md is enclosed by two `---` lines, and that the YAML syntax is correct.

---

## Next Steps

- [Tutorial 2: Debugging Your First Bug](debugging-first-bug.md) -- Learn to use strace to locate and fix issues
- [Tutorial 3: Composing a Multi-Agent Workflow](composing-multi-agent-workflow.md) -- Learn to orchestrate multiple agents with Compose

## Related Documentation

- [Core Concepts: Skill](/guide/concepts) -- The Skill conceptual model and four-layer capability architecture
- [Reference: Agent and Skill Manifests](/reference/agents-skills) -- Complete field descriptions for agent.yaml and SKILL.md
