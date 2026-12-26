# MCP Integration

Rnix connects to Model Context Protocol (MCP) servers and offers their tools to agents like its own tools.

---

## Overview

MCP is a standard for connecting AI models to external tools and data sources. Rnix mounts each MCP server as a VFS device, and every tool of the server becomes a tool of the agent:

```
Agent Process
    │  calls mcp__github__search_repositories
    ▼
/mnt/mcp/1-github/tools/search_repositories
    │
    ▼
MCP Transport (stdio or HTTP)
    │  tools/call
    ▼
MCP Server
```

### Tool Names

When a server is mounted, Rnix asks it for its tools and gives them to the LLM with their name, description and parameters. The name is `mcp__<server>__<tool>`, for example `mcp__playwright__browser_navigate`. Characters other than letters, digits, `_` and `-` become `_`, and names longer than 64 characters are shortened.

> CLI providers (`claude-cli`, `codex-cli`, …) work with the tools of their own CLI. To give such an agent MCP servers, configure them in that CLI.

---

## Configuring MCP Servers

### Defining Servers

Servers are defined in `mcp.yaml`:

- `~/.config/rnix/mcp.yaml` — for all projects. Read when the daemon starts; run `rnix daemon stop` after a change.
- `<project>/.rnix/mcp.yaml` — for one project. Read for every spawn. A server with the same name replaces the global one.

```yaml
servers:
  playwright:
    command: npx
    args: ["-y", "@playwright/mcp@latest"]

  github:
    command: npx
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "${GITHUB_TOKEN}"

  internal-docs:
    transport_type: http
    url: https://mcp.example.com/mcp
    headers:
      Authorization: "Bearer ${DOCS_TOKEN}"
```

### In Agent Manifests

`mcp` in `agent.yaml` lists the names of the servers the agent needs:

```yaml
# agents/my-agent/agent.yaml
name: my-agent
description: "Agent with a browser and GitHub"
mcp:
  - playwright
  - github
```

A name that is not defined in `mcp.yaml` makes the agent fail to load.

### mcp.yaml Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `transport_type` | `string` | `stdio` | `stdio` starts a program; `http` connects to a URL. `type` is accepted as another name for this field |
| `command` | `string` | — | Program to start. Required for `stdio` |
| `args` | `[]string` | — | Command-line arguments |
| `env` | `map` | — | Environment variables of the program |
| `url` | `string` | — | Address of the server. Required for `http` |
| `headers` | `map` | — | HTTP headers sent with every request |
| `instructions` | `string` | — | Text added to the system prompt of agents that use the server |
| `mount_timeout` | `duration` | `5s` | Time limit for connecting |
| `request_timeout` | `duration` | `60s` | Time limit for one tool call |
| `max_output_bytes` | `int` | `4194304` | Size limit of one tool result |

In addition, a tool result that enters the agent's context is cut at about 25,000 tokens.

Servers started with `npx` or `uvx` may download packages first. If the first start exceeds 5 seconds, raise `mount_timeout`:

```yaml
servers:
  dataset:
    command: python
    args: ["./mcp-servers/data-server.py"]
    mount_timeout: 30s
    request_timeout: 120s
```

### API Keys and Other Variables

`${NAME}` in `env` and `headers` is replaced with the value from the environment of the **daemon**. The project's `.env` files are not used here.

A server inherits the environment of the daemon, but **without the API keys that Rnix uses itself**, that is, the variables named by `api_key_env` in your configuration. If a server needs such a key, pass it explicitly:

```yaml
servers:
  image-tools:
    command: npx
    args: ["-y", "my-image-server"]
    env:
      OPENAI_API_KEY: "${OPENAI_API_KEY}"
```

---

## Mount Lifecycle

### 1. Mounting on Spawn

When an agent is spawned, its servers are mounted one after the other, with the project directory as their working directory. If one of them cannot be mounted, those already mounted are removed and the spawn fails.

Child processes do not share the mounts of their parent. A child gets its own if its agent lists the servers.

### 2. Usage During Execution

The agent calls the tools by name. Below that, a call is an ordinary sequence of VFS operations: open `/mnt/mcp/1-github/tools/search_repositories`, write the arguments, read the result, close.

### 3. Failures and Reconnection

- Before each call Rnix checks that a stdio server is still running. If it has exited, it is restarted up to 3 times, with waits of 1, 2 and 4 seconds.
- If the server has not been used for 30 seconds, it is pinged first.
- When all restarts fail, the mount stays in the state `backoff_exhausted` and further calls fail immediately with `DEVICE_DISCONNECTED`.
- An HTTP server that has dropped the session gets a new one, once per call.

Errors and restarts appear in `rnix strace` as `mcp.error` and `mcp.reconnect`.

### 4. Unmounting on Exit

When the process ends, its servers are unmounted. A stdio server runs in a process group of its own: the group receives `SIGTERM`, and `SIGKILL` if it has not exited after 5 seconds. An error while unmounting does not hold up the exit. `rnix daemon stop` unmounts all servers; on Linux they are also ended if the daemon crashes.

### 5. Mounting Again on Resume

When a process is resumed (see [Process Resume](/guide/process-resume)), its servers are mounted again with the configuration saved with the process and under the same paths. A server that cannot be mounted is left out, and the process continues without its tools.

---

## MCP Management Commands

### `rnix mcp list`

Lists the servers that are mounted right now, with the columns `NAME`, `TRANSPORT`, `STATUS`, `TOOLS`, `RESOURCES` and `LAST CHECK`. Without mounts it prints `No active MCP mounts.`

### `rnix mcp test`

Checks a server from the global `mcp.yaml` without spawning an agent. It connects, asks for tools, resources and prompts, and disconnects:

```bash
rnix mcp test playwright
```

The daemon must be running. The command exits with `1` if a step fails. Resources and prompts are optional; a server without them is not an error.

### `rnix mcp logs`

Shows the most recent stderr output of a mounted server (up to 256 lines):

```bash
rnix mcp logs github
```

### `rnix mcp reload`

Reads the global `mcp.yaml` again so that `rnix mcp test` can check new or changed servers. Servers that are already mounted are not affected. For agents to use the changes, restart the daemon.

### `rnix check mcp`

Checks the prerequisites: Node.js, `npx`, whether `mcp.yaml` can be read, and a Chromium installation if a Playwright server is configured. It does not start any server and does not need the daemon. The command exits with `1` if there are errors.

### `rnix init --with-mcp-examples`

Writes an example `mcp.yaml` with a Playwright server to `~/.config/rnix/`. An existing file is kept. The built-in agent `playwright-demo` uses this server:

```bash
rnix init --with-mcp-examples
rnix check mcp
rnix mcp test playwright
rnix --agent playwright-demo --intent "open https://example.com and describe the page"
```

---

## VFS Path Mapping

| VFS Path | MCP Operation | Read | Write |
|----------|---------------|------|-------|
| `/mnt/mcp/{mount}/` | — | Returns `["tools","resources"]` | — |
| `/mnt/mcp/{mount}/tools` | `tools/list` | Returns tool list | — |
| `/mnt/mcp/{mount}/tools/{name}` | `tools/call` | Returns last call result | Invokes tool |
| `/mnt/mcp/{mount}/resources` | `resources/list` | Returns resource list | — |
| `/mnt/mcp/{mount}/resources/{uri}` | `resources/read` | Reads resource content | — |

`{mount}` is `{pid}-{server}`. A `github` server used by process 3 is mounted at `/mnt/mcp/3-github`.

---

## Permissions

- An agent may use every server listed in its `agent.yaml`; no `allowed-tools` entry is needed.
- Listing a server does not restrict the other tools of the agent.
- A process cannot use the mounts of another process.

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Server name not defined in `mcp.yaml` | The agent fails to load |
| Server does not start or connect in time | The spawn fails, all mounts are removed |
| Server does not answer the request for its tools | The error is logged; the agent runs without the tools of this server |
| Tool call fails | The agent receives the error as the result of the call |
| Server exits during execution | Restarted up to 3 times, then calls fail with `DEVICE_DISCONNECTED` |
| Server fails to mount on resume | The process continues without it |

---

## Related Documentation

- [Configuration](/guide/configuration) — All configuration files
- [Process Resume](/guide/process-resume) — Resuming processes
- [Architecture](/guide/architecture) — MCP mount mechanism internals
- [Core Concepts](/guide/concepts) — VFS device model
- [Reference Manual](/reference/) — VFS path specification
