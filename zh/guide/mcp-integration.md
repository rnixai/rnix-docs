# MCP 集成

Rnix 可以连接 Model Context Protocol (MCP) 服务器，把服务器的工具像自带工具一样提供给智能体。

---

## 概述

MCP 是连接 AI 模型与外部工具和数据源的标准协议。Rnix 把每个 MCP 服务器挂载为 VFS 设备，服务器的每个工具都成为智能体的工具：

```
Agent 进程
    │  调用 mcp__github__search_repositories
    ▼
/mnt/mcp/1-github/tools/search_repositories
    │
    ▼
MCP Transport（stdio 或 HTTP）
    │  tools/call
    ▼
MCP 服务器
```

### 工具名称

挂载服务器时，Rnix 向它查询工具列表，并把名称、描述和参数提供给 LLM。名称格式为 `mcp__<服务器>__<工具>`，例如 `mcp__playwright__browser_navigate`。字母、数字、`_` 和 `-` 以外的字符变为 `_`，超过 64 个字符的名称会被缩短。

> CLI 提供商（`claude-cli`、`codex-cli` 等）使用各自 CLI 的工具。要给这类智能体提供 MCP 服务器，请在对应的 CLI 中配置。

---

## 配置 MCP 服务器

### 定义服务器

服务器在 `mcp.yaml` 中定义：

- `~/.config/rnix/mcp.yaml` — 对所有项目生效。daemon 启动时读取，修改后运行 `rnix daemon stop`。
- `<project>/.rnix/mcp.yaml` — 对单个项目生效，每次 spawn 都会读取。同名服务器取代全局的。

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

### 在 Agent 清单中引用

`agent.yaml` 的 `mcp` 列出智能体需要的服务器名：

```yaml
# agents/my-agent/agent.yaml
name: my-agent
description: "带有浏览器和 GitHub 的智能体"
mcp:
  - playwright
  - github
```

引用了 `mcp.yaml` 中没有定义的名称时，智能体加载失败。

### mcp.yaml 字段

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `transport_type` | `string` | `stdio` | `stdio` 启动一个程序；`http` 连接一个 URL。该字段也可以写作 `type` |
| `command` | `string` | — | 要启动的程序。`stdio` 必填 |
| `args` | `[]string` | — | 命令行参数 |
| `env` | `map` | — | 程序的环境变量 |
| `url` | `string` | — | 服务器地址。`http` 必填 |
| `headers` | `map` | — | 每个请求都发送的 HTTP 头 |
| `instructions` | `string` | — | 加入使用该服务器的智能体 system prompt 的说明 |
| `mount_timeout` | `duration` | `5s` | 建立连接的时限 |
| `request_timeout` | `duration` | `60s` | 单次工具调用的时限 |
| `max_output_bytes` | `int` | `4194304` | 单个工具结果的大小上限 |

此外，进入智能体上下文的工具结果在约 25,000 token 处截断。

用 `npx` 或 `uvx` 启动的服务器可能要先下载软件包。如果首次启动超过 5 秒，请调大 `mount_timeout`：

```yaml
servers:
  dataset:
    command: python
    args: ["./mcp-servers/data-server.py"]
    mount_timeout: 30s
    request_timeout: 120s
```

### API Key 与其他变量

`env` 和 `headers` 中的 `${NAME}` 会替换为 **daemon** 环境中的值，不使用项目的 `.env` 文件。

服务器继承 daemon 的环境，但**不包括 Rnix 自己使用的 API key**，即配置中 `api_key_env` 指定的变量。服务器需要这类 key 时，要显式传入：

```yaml
servers:
  image-tools:
    command: npx
    args: ["-y", "my-image-server"]
    env:
      OPENAI_API_KEY: "${OPENAI_API_KEY}"
```

---

## 挂载生命周期

### 1. Spawn 时挂载

spawn 智能体时，依次挂载它的服务器，工作目录为项目目录。只要有一个挂载失败，已挂载的会被移除，spawn 失败。

子进程不共享父进程的挂载。子进程的 agent 列出了服务器时，会得到自己的挂载。

### 2. 执行期间使用

智能体按名称调用工具。在底层，一次调用就是一组普通的 VFS 操作：打开 `/mnt/mcp/1-github/tools/search_repositories`，写入参数，读取结果，关闭。

### 3. 故障与重连

- 每次调用前，Rnix 检查 stdio 服务器是否仍在运行。已退出则重启，最多 3 次，分别等待 1、2、4 秒。
- 服务器超过 30 秒未使用时，先 ping 一次。
- 重启全部失败后，挂载停留在 `backoff_exhausted` 状态，之后的调用立即以 `DEVICE_DISCONNECTED` 失败。
- HTTP 服务器丢弃了会话时会重新建立，每次调用最多一次。

错误和重启在 `rnix strace` 中显示为 `mcp.error` 和 `mcp.reconnect`。

### 4. 退出时卸载

进程结束时卸载它的服务器。stdio 服务器运行在独立的进程组中：先向进程组发送 `SIGTERM`，5 秒后仍未退出则发送 `SIGKILL`。卸载出错不会阻塞进程退出。`rnix daemon stop` 会卸载所有服务器；在 Linux 上，daemon 崩溃时它们也会结束。

### 5. 恢复时重新挂载

恢复进程时（参见[进程恢复](/zh/guide/process-resume)），按随进程保存的配置重新挂载服务器，路径不变。无法挂载的服务器会被略过，进程在没有其工具的情况下继续运行。

---

## MCP 管理命令

### `rnix mcp list`

列出当前已挂载的服务器，包括 `NAME`、`TRANSPORT`、`STATUS`、`TOOLS`、`RESOURCES` 和 `LAST CHECK` 列。没有挂载时输出 `No active MCP mounts.`

### `rnix mcp test`

不启动智能体，检查全局 `mcp.yaml` 中的一个服务器：连接，查询工具、资源和提示词，然后断开：

```bash
rnix mcp test playwright
```

需要 daemon 正在运行。任一步失败时退出码为 `1`。资源和提示词是可选的，服务器不支持不算错误。

### `rnix mcp logs`

显示已挂载服务器最近的 stderr 输出（最多 256 行）：

```bash
rnix mcp logs github
```

### `rnix mcp reload`

重新读取全局 `mcp.yaml`，使 `rnix mcp test` 可以检查新增或修改的服务器。已挂载的服务器不受影响。要让智能体使用新配置，请重启 daemon。

### `rnix check mcp`

检查前置条件：Node.js、`npx`、`mcp.yaml` 能否读取，以及配置了 Playwright 服务器时是否装有 Chromium。它不启动任何服务器，也不需要 daemon。有错误时退出码为 `1`。

### `rnix init --with-mcp-examples`

在 `~/.config/rnix/` 写入带 Playwright 服务器的示例 `mcp.yaml`，已有文件会保留。内置智能体 `playwright-demo` 使用该服务器：

```bash
rnix init --with-mcp-examples
rnix check mcp
rnix mcp test playwright
rnix --agent playwright-demo --intent "打开 https://example.com 并描述页面"
```

---

## VFS 路径映射

| VFS 路径 | MCP 操作 | Read 行为 | Write 行为 |
|----------|----------|----------|------------|
| `/mnt/mcp/{mount}/` | — | 返回 `["tools","resources"]` | — |
| `/mnt/mcp/{mount}/tools` | `tools/list` | 返回工具列表 | — |
| `/mnt/mcp/{mount}/tools/{name}` | `tools/call` | 返回上次调用结果 | 发起工具调用 |
| `/mnt/mcp/{mount}/resources` | `resources/list` | 返回资源列表 | — |
| `/mnt/mcp/{mount}/resources/{uri}` | `resources/read` | 读取资源内容 | — |

`{mount}` 为 `{pid}-{server}`。进程 3 使用的 `github` 服务器挂载在 `/mnt/mcp/3-github`。

---

## 权限

- 智能体可以使用 `agent.yaml` 中列出的所有服务器，无需写进 `allowed-tools`。
- 列出服务器不会限制智能体的其他工具。
- 进程不能使用其他进程的挂载。

---

## 错误处理

| 场景 | 行为 |
|------|------|
| 服务器名没有在 `mcp.yaml` 中定义 | 智能体加载失败 |
| 服务器未能启动或未按时连接 | spawn 失败，移除所有挂载 |
| 服务器不响应工具列表查询 | 记录错误，智能体在没有该服务器工具的情况下运行 |
| 工具调用失败 | 错误作为调用结果返回给智能体 |
| 服务器在执行期间退出 | 最多重启 3 次，之后调用以 `DEVICE_DISCONNECTED` 失败 |
| 恢复时服务器挂载失败 | 进程继续运行，不使用该服务器 |

---

## 相关文档

- [配置指南](/zh/guide/configuration) — 所有配置文件
- [进程恢复](/zh/guide/process-resume) — 恢复进程
- [架构设计](/zh/guide/architecture) — MCP 挂载机制内部实现
- [核心概念](/zh/guide/concepts) — VFS 设备模型
- [参考手册](/zh/reference/) — VFS 路径规范
