# Quick Start Guide

Get Rnix installed and running your first AI agent in under 15 minutes.

---

## Prerequisites

### Go

Go 1.26 or later:

```bash
$ go version
go version go1.26.0 linux/amd64
```

If not installed, visit [go.dev/dl](https://go.dev/dl/).

### LLM Provider

Rnix supports multiple LLM providers. The default provider is **DeepSeek** (via OpenAI-compatible API):

- **DeepSeek API** (default) — set the `DEEPSEEK_API_KEY` environment variable. Model: `deepseek-flash`
- **Claude Code CLI** — `npm install -g @anthropic-ai/claude-code`, use with `--provider claude`
- **Cursor CLI** — install it and sign in, use with `--provider cursor`
- **Other OpenAI-compatible APIs** (Ollama, Groq, etc.) — configure in `~/.config/rnix/providers.yaml` after `rnix init`

---

## Install

```bash
go install github.com/rnixai/rnix/cmd/rnix@latest
```

Verify:

```bash
$ rnix version
rnix v0.20.0
commit:  cd9c568
built:   2026-12-26T07:23:57Z
```

### Build from Source

```bash
git clone https://github.com/rnixai/rnix.git
cd rnix
make build    # → ./rnix
```

---

## Initialize Configuration

Run `rnix init` to create the configuration environment:

```bash
$ rnix init
initialized global config: /home/you/.config/rnix
initialized project config: /home/you/my-project/.rnix
```

This creates global configuration at `~/.config/rnix/` (providers, agents, skills) and project-level configuration at `.rnix/`. See [Configuration Guide](/guide/configuration) for details.

---

## Run Your First Agent

```bash
$ rnix -i "Analyze the code quality of ./cmd/rnix/main.go"
[kernel] spawning PID 1 (uuid: …0a1b2c, deepseek/deepseek-flash)...
[agent/1] step 1: /dev/fs → package main  import (...
[agent/1] step 2: ## Code Quality Analysis
══ Result ══════════════════════════════════════════════════════════════════════
  ## Code Quality Analysis
  1. Error handling: consistent use of structured errors
  2. Import organization: clean and grouped
  ...
════════════════════════════════════════════════════════════════════════════════
[kernel] PID 1 exited(0) | deepseek/deepseek-flash | tokens: 1234 | elapsed: 6.2s
```

The daemon starts automatically on first use and exits after 60s idle. Process IDs keep increasing between runs, so use the PID shown on your screen (or by `rnix ps`) in the commands below.

---

## Use a Named Agent

```bash
$ rnix -i "Check for security vulnerabilities" --agent=code-analyst
```

Agents are defined in `agents/<name>/agent.yaml` (in `~/.config/rnix/` or `.rnix/`) with role instructions and skill references.

---

## Trace Syscalls (strace)

See exactly what your agent is doing:

```bash
# Terminal A: run an agent
$ rnix -i "Analyze project structure"

# Terminal B: attach strace
$ rnix strace 1
[strace] attached to PID 1
[  0.013s] Open(flags=2, path="/dev/llm/deepseek") → 3    1ms  ← LLM call
[  5.214s] Write(fd=3, model="deepseek-flash", reasoning_effort="", size=1234) → <nil>    5.20s  ← slow op
[  5.216s] Read(fd=3, length=1048576) → 892    2ms
[  5.217s] Open(flags=0, path="/dev/fs/README.md") → 4    0µs
[  5.218s] Read(fd=4, length=1048576) → 2048    1ms
[  5.218s] Close(fd=4) → <nil>    0µs
...
```

---

## Interactive Debugging (gdb)

Attach to a running agent for breakpoints, stepping, and inspection:

```bash
$ rnix gdb 1
[gdb] attaching to PID 1...
[gdb] attached to PID 1 (state=running, intent="Analyze project structure")
[gdb] tokens used: 2340
[gdb] type 'help' for commands, 'detach' to disconnect

gdb> break syscall Write
[gdb] breakpoint 1 set
gdb>
[gdb] breakpoint hit: syscall breakpoint hit: Write
[gdb] breakpoint ID: 1
gdb> step reasoning
[gdb] stepping reasoning

[gdb] step reasoning (step #3)
gdb> continue
[gdb] resumed
gdb> detach

[gdb] detached from PID 1
```

---

## Manage Processes

```bash
$ rnix ps                    # List all processes
$ rnix kill 1                # Send SIGTERM to PID 1
$ rnix top                   # Real-time TUI process monitor
$ rnix log 1                 # View reasoning logs
$ rnix daemon status         # Check daemon status
$ rnix daemon stop           # Stop daemon
```

---

## Multi-Agent Orchestration

### Compose (YAML workflow)

```yaml
# .rnix/compose.yaml
version: "1.0"
intent: "Code review workflow"
agents:
  analyzer:
    intent: "Analyze code quality"
    agent: "code-analyst"
  docs:
    intent: "Generate improvement docs"
    depends_on:
      analyzer: completed
```

```bash
$ rnix compose up
```

### AgentShell (pipe syntax)

```bash
$ rnix -i 'spawn "Analyze code" --agent=code-analyst | spawn "Generate docs"'
```

### Declarative Intent

```bash
$ rnix apply "Refactor auth module to use JWT"   # Shows the sub-tasks and asks first
$ rnix intent status
```

---

## LLM Serve Gateway

Expose your LLM providers as an OpenAI-compatible API:

```bash
$ export RNIX_SERVE_TOKEN=choose-a-key
$ rnix serve
Serving 2 providers on http://127.0.0.1:8080
API key: the value of RNIX_SERVE_TOKEN

$ curl http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer $RNIX_SERVE_TOKEN" \
  -d '{"model": "claude", "messages": [{"role": "user", "content": "Hello"}]}'
```

Without `RNIX_SERVE_TOKEN`, Rnix creates a key for each run and prints it.

---

## Troubleshooting

### Daemon won't start

If commands show connection errors, the daemon may be stuck. Restart it:

```bash
$ rnix daemon stop
$ rnix daemon start
```

### LLM command not found

If you see `exec: "claude": executable file not found`, install the Claude Code CLI:

```bash
npm install -g @anthropic-ai/claude-code
```

### Permission denied on /dev/shell

When an agent's skills declare `allowed-tools`, the agent can only use the tools listed there. If it needs to run commands, add `Bash` to your SKILL.md frontmatter:

```yaml
allowed-tools: Read Write Edit Glob Grep Bash
```

### Timeout errors

LLM calls time out after 5 minutes by default, or 15 minutes for CLI providers. Set `timeout_sec` (in seconds) for the provider in `providers.yaml`, or check your network connection to the LLM provider.

---

## What's Next

| Goal | Guide |
|------|-------|
| Understand the OS model | [Core Concepts](/guide/concepts) |
| Create agents and skills | [Agents & Skills](/guide/agents-and-skills) |
| Write agent scripts | [AgentShell](/guide/agentshell) |
| Deep debugging | [Debugging](/guide/debugging) |
| Multi-agent workflows | [Compose](/guide/compose) |
| Configure LLM providers | [LLM Providers](/guide/llm-providers) |
| Full API reference | [Reference Manual](/reference/) |
