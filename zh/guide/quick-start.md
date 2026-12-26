# Rnix 快速上手指南

本指南帮助你在 15 分钟内完成 Rnix 的安装和首次运行，体验 AI 智能体操作系统的核心功能。

---

## 前置条件

### Go 环境

确认已安装 Go 1.26 或更高版本：

```bash
$ go version
go version go1.26.0 linux/amd64
```

如果未安装，请前往 [Go 官方下载页面](https://go.dev/dl/) 安装。

### LLM 提供商

Rnix 支持多种 LLM 提供商。默认提供商为 **DeepSeek**（通过 OpenAI 兼容 API）：

- **DeepSeek API**（默认）— 设置 `DEEPSEEK_API_KEY` 环境变量。模型：`deepseek-flash`
- **Claude Code CLI** — `npm install -g @anthropic-ai/claude-code`，使用 `--provider claude` 切换
- **Cursor CLI** — 安装并登录 Cursor CLI，使用 `--provider cursor` 切换
- **其他 OpenAI 兼容 API**（Ollama、Groq 等）— 运行 `rnix init` 后在 `~/.config/rnix/providers.yaml` 中配置

---

## 安装 Rnix

使用 `go install` 一键安装：

```bash
go install github.com/rnixai/rnix/cmd/rnix@latest
```

验证安装成功：

```bash
$ rnix version
rnix v0.20.0
commit:  cd9c568
built:   2026-12-26T07:23:57Z
```

### 初始化配置

首次使用前，运行 `rnix init` 创建配置环境：

```bash
$ rnix init
initialized global config: /home/you/.config/rnix
initialized project config: /home/you/my-project/.rnix
```

这会创建全局配置目录 `~/.config/rnix/`（包含 `providers.yaml`、`agents/`、`skills/`）和项目级配置目录 `.rnix/`。

---

## 首次运行

### 最简用法

向 Rnix 传递一个意图字符串，即可 Spawn 一个智能体进程来完成任务：

```bash
$ rnix -i "分析 ./README.md"
```

首次运行时，Rnix 会自动启动一个后台 daemon 进程来管理内核和进程表。daemon 通过 Unix domain socket 与 CLI 通信，空闲 60 秒后自动退出。你也可以通过 `rnix daemon status` 查看状态，或 `rnix daemon stop` 手动停止。

你将看到类似以下的输出：

```
[kernel] spawning PID 1 (uuid: …0a1b2c, deepseek/deepseek-flash)...
[agent/1] step 1: /dev/fs → # Rnix  An operating system for AI agents...
[agent/1] step 2: ## README.md 分析
══ Result ══════════════════════════════════════════════════════════════════════
  ## README.md 分析

  该文件是 Rnix 项目的入口说明文档，包含项目简介、安装方式和基本用法。
  结构清晰，涵盖了新用户上手所需的关键信息...
════════════════════════════════════════════════════════════════════════════════
[kernel] PID 1 exited(0) | deepseek/deepseek-flash | tokens: 1024 | elapsed: 5.3s
```

### 解读输出

| 输出行 | 含义 |
|--------|------|
| `[kernel] spawning PID 1 (uuid: …0a1b2c, deepseek/deepseek-flash)...` | 内核正在创建智能体进程，分配 PID 1（UUID 只显示末 6 位），使用 deepseek 提供商的 deepseek-flash 模型 |
| `[agent/1] step 1: /dev/fs → ...` | PID 1 的智能体完成了第 1 步：通过 `/dev/fs` 读取文件，箭头后是结果的开头 |
| `[agent/1] step 2: ...` | 第 2 步得出了答案，显示答案的第一行 |
| `══ Result ══...` | 双线边框内是智能体的最终输出结果 |
| `[kernel] PID 1 exited(0)` | 进程正常退出（退出码 0） |
| `deepseek/deepseek-flash` | 使用的 provider/model |
| `tokens: 1024` | 本次执行消耗的 token 数量 |
| `elapsed: 5.3s` | 总耗时 |

PID 在多次运行之间持续递增，后面的命令请使用屏幕上（或 `rnix ps`）显示的 PID。

---

## 使用 Agent

Agent 定义了智能体的身份和角色。通过 `--agent` 参数可以使用预定义的 Agent：

```bash
$ rnix -i "分析 ./cmd/rnix/main.go" --agent=code-analyst
```

`code-analyst` 是 Rnix 内置的参考 Agent，专门用于分析代码质量、识别潜在问题并提供改进建议。它引用了 `code-analysis` Skill，可以使用文件工具（`/dev/fs`）和 Shell（`/dev/shell`）。

### 选择 LLM 提供商

默认使用 DeepSeek API（`/dev/llm/deepseek`）。通过 `--provider` flag 切换到其他提供商：

```bash
$ rnix -i "分析代码" --provider=claude

# 或配合 --agent 使用
$ rnix -i "分析代码" --agent=code-analyst --provider=claude
```

也可以在 Agent 定义中指定默认 provider（`agents/*/agent.yaml`）：

```yaml
models:
  provider: claude
  preferred: sonnet
```

优先级：`--provider` CLI flag > agent.yaml `models.provider` > `providers.yaml` 中的 `default_provider`（初始为 `deepseek`）

用默认提供商运行 `code-analyst` 时，输出类似：

```
[kernel] spawning PID 2 (uuid: …0d3e4f, deepseek/deepseek-flash)...
[agent/2] step 1: /dev/fs → package main  import (...
[agent/2] step 2: /dev/shell → ...
[agent/2] step 3: ## 代码分析报告: cmd/rnix/main.go
══ Result ══════════════════════════════════════════════════════════════════════
  ## 代码分析报告: cmd/rnix/main.go

  ### 总体评价
  该文件是 Rnix CLI 的入口点，结构清晰，职责明确...

  ### 发现
  - **Info** — 全局变量较多，可考虑封装到结构体中
  - **Info** — 建议为 runRoot 添加更多错误分类处理
════════════════════════════════════════════════════════════════════════════════
[kernel] PID 2 exited(0) | deepseek/deepseek-flash | tokens: 2340 | elapsed: 12.5s
```

> 💡 想了解 Agent 和 Skill 的设计原理？请参阅 [核心概念文档](/zh/guide/concepts) 中的"Agent 与 Skill"章节。

---

## strace 调试体验

`strace`（Agent Strace）是 Rnix 的调试工具，类似 Unix 的 `strace`，可以实时查看智能体进程的每一步系统调用（Syscall），帮助你理解智能体的完整执行过程。

得益于 daemon 架构，`strace` 支持跨终端操作——你可以在任意终端追踪任意正在运行的进程，无需在启动进程的终端中操作。

### 使用方法

在一个终端启动一个智能体任务：

```bash
# 终端 A
$ rnix -i "分析当前项目结构并给出建议"
```

打开另一个终端，用 `rnix ps` 找到正在运行的进程 PID，然后 attach：

```bash
# 终端 B
$ rnix strace 1
```

### 预期输出

```
[strace] attached to PID 1
[  0.013s] Open(flags=2, path="/dev/llm/deepseek") → 3    1ms  ← LLM call
[  5.214s] Write(fd=3, model="deepseek-flash", reasoning_effort="", size=1234) → <nil>    5.20s  ← slow op
[  5.216s] Read(fd=3, length=1048576) → 892    2ms
[  5.217s] Open(flags=0, path="/dev/fs/README.md") → 4    0µs
[  5.218s] Read(fd=4, length=1048576) → 2048    1ms
[  5.218s] Close(fd=4) → <nil>    0µs
[strace] detached from PID 1 (process exited)
```

### 解读关键 Syscall

| Syscall 行 | 含义 |
|------------|------|
| `Open(flags=2, path="/dev/llm/deepseek")` | 打开 LLM 推理设备 |
| `Write(fd=3, model=..., size=1234)` | 向 LLM 发送推理请求（1234 字节） |
| `Read(fd=3, ...)` | 读取 LLM 响应 |
| `Open(flags=0, path="/dev/fs/README.md")` | 智能体请求读取文件（工具调用） |
| `Close(fd=4)` | 关闭文件设备 |
| `← LLM call` | 标注打开 `/dev/llm/` 设备的操作 |
| `← slow op` | 标注耗时超过 1 秒的操作（通常是 LLM 推理） |

> 💡 `<nil>` 表示操作成功且无返回值（类似其他语言中的 `null` 或 `void`）。

按 `Ctrl+C` 可随时脱离 strace，不会影响被追踪的进程。

---

## 进程管理

Rnix 的进程在系统级别可见——与 Unix 进程一样，你可以在任意终端查看和管理所有正在运行的智能体进程，无论它们是从哪个终端启动的。

### 查看进程列表

```bash
$ rnix ps
```

输出示例：

```
  PID   STATE       SKILL                     TOKENS   ACTIVE           ELAPSED
─────   ─────────   ───────────────   ──────────────   ─────────────   ────────
    1   running     code-analysis                456   1s/4                3.2s

1 active, 1 total
```

加 `-a` 可以同时显示已结束的历史进程。使用 `--json` 获取 JSON 格式输出，方便脚本处理：

```bash
$ rnix ps --json
```

输出示例：

```json
{
  "ok": true,
  "data": {
    "processes": [
      {
        "pid": 1,
        "uuid": "019746a0-1234-7000-8000-0000000a1b2c",
        "ppid": 0,
        "state": "running",
        "intent": "分析 ./README.md",
        "skills": ["code-analysis"],
        "tokens_used": 456,
        "elapsed_ms": 3200
      }
    ]
  }
}
```

### 终止进程

你可以从任意终端终止正在运行的进程：

```bash
$ rnix kill 1
[kernel] PID 1: signal sent (SIGTERM)
```

如果没有任何 `rnix` 实例运行（daemon 未启动），`rnix ps` 会输出 "No active processes."，`rnix kill` 会输出标准错误提示——不会崩溃或报连接错误。

---

## 常见问题

### Daemon 无法启动

如果命令显示连接错误，daemon 可能卡住。重启它：

```bash
$ rnix daemon stop
$ rnix daemon start
```

### LLM 命令未找到

如果看到 `exec: "claude": executable file not found`，需要安装 Claude Code CLI：

```bash
npm install -g @anthropic-ai/claude-code
```

### /dev/shell 权限被拒绝

Agent 引用的 Skill 声明了 `allowed-tools` 时，智能体只能使用其中列出的工具。如果它需要执行命令，请在 SKILL.md frontmatter 中加上 `Bash`：

```yaml
allowed-tools: Read Write Edit Glob Grep Bash
```

### 超时错误

LLM 调用默认 5 分钟超时，CLI 类提供商为 15 分钟。可在 `providers.yaml` 中为该提供商设置 `timeout_sec`（秒），或检查到 LLM 提供商的网络连接。

---

## 下一步

恭喜！你已经体验了 Rnix 的核心功能。以下资源帮助你进一步探索：

- **[核心概念文档](/zh/guide/concepts)** — 深入理解进程、VFS、Syscall、Agent 与 Skill 的设计哲学
- **[参考手册](/zh/reference/)** — 完整的 CLI 命令参考、Syscall 签名和 Manifest 字段说明
- **Agent 和 Skill 扩展** — 创建自定义 Agent（`~/.config/rnix/agents/` 或 `.rnix/agents/`）和 Skill（`~/.config/rnix/skills/` 或 `.rnix/skills/`），扩展 Rnix 的能力边界

### 实战教程

想要手把手学习 Rnix 开发？查看 [教程目录](/zh/tutorials/)：

1. **[编写第一个 Skill](/zh/tutorials/writing-first-skill)** — 创建 Skill、Agent 并运行（~20 分钟）
2. **[调试第一个 bug](/zh/tutorials/debugging-first-bug)** — 使用 strace 定位和修复问题（~15 分钟）
3. **[组合多智能体工作流](/zh/tutorials/composing-multi-agent-workflow)** — 用 Compose 编排多智能体协作（~25 分钟）
