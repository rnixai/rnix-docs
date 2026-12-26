## 2. VFS 路径规范

### 2.1 概述

VFS（虚拟文件系统）是 Rnix 的统一资源抽象层，遵循 Unix "一切皆文件"的哲学。所有外部资源通过 VFS 设备路径访问。

**设备模型：** 每个 VFS 路径映射到一个 `VFSFileFactory`，由 `DeviceRegistry` 管理注册和查找。

**路径匹配机制：**

1. **精确匹配** — 路径与注册路径完全一致
2. **最长前缀匹配** — 路径以注册路径开头，选择最长前缀；剩余部分作为 `subpath` 传递给设备工厂

**已注册设备路径：**

| VFS 路径 | 驱动模块 | 工具 | 说明 |
|---------|---------|---------|------|
| `/dev/llm/<provider>` | `drivers/llm` | — | LLM 调用；`providers.yaml` 中每个提供商对应一个设备 |
| `/dev/fs` | `drivers/fs` | `Read`、`Write`、`Edit`、`Glob`、`Grep` | 宿主文件系统（subpath 作为文件路径） |
| `/dev/shell` | `drivers/shell` | `Bash` | Shell 命令执行 |
| `/dev/web` | `drivers/web` | `WebFetch`、`WebSearch` | Web 访问（抓取 + 搜索） |
| `/dev/lsp` | `drivers/lsp` | `LSP` | LSP 代码智能 |
| `/dev/tasks` | `drivers/tasks` | `TaskCreate`、`TaskUpdate`、`TaskList`、`TaskGet` | 任务列表 |
| `/dev/memory/commit` | `drivers/memory` | `MemoryCommit` | 持久化知识 |
| `/dev/memory/recall` | `drivers/memory` | `MemoryRecall` | 搜索历史会话和知识 |
| `/dev/memory/profile` | `drivers/memory` | `MemoryProfile` | 用户画像 |
| `/dev/skills/manage` | `drivers/skills` | `SkillManage` | 创建、修改或删除技能；默认关闭 |
| `/dev/intent` | `drivers/intent` | `IntentDecompose`、`IntentStatus`、`IntentConfirm`、`IntentExecute` | 意图分解与执行 |
| `/dev/tty` | `drivers/tty` | `AskUserQuestion` | 向用户提问 |
| `/dev/cron` | `drivers/cron` | `CronCreate`、`CronList`、`CronDelete` | 定时任务 |
| `/mnt/mcp/{pid}-{server}` | `drivers/mcp` | MCP 服务器提供的工具 | 为进程挂载的 MCP 服务器 |
| `/proc` | `vfs/proc.go` | — | 动态进程信息 |

设备在 daemon 启动时注册；MCP 服务器在使用它的进程启动时挂载。LLM 通过工具使用设备：内核打开设备，以 JSON 写入工具参数，读出结果后关闭。

每次调用工具前，内核检查进程的限制：先查禁用设备，再查工具白名单，最后查设备白名单。MCP 挂载只能由它所属的进程使用。

### 2.2 /dev/llm/{provider} — LLM 驱动设备

设备名就是 `providers.yaml` 中提供商的 `name`，例如 `/dev/llm/claude`。`driver` 字段决定调用方式：`claude-cli`、`cursor-cli`、`codex-cli`、`qwen-cli`、`openai`、`openai-responses`、`anthropic` 或 `gemini`。见 [LLM 提供商](/zh/guide/llm-providers)。

**Write 请求格式（JSON，主要字段）：**

```json
{
  "intent": "分析代码",
  "system_prompt": "...",
  "model": "deepseek-flash",
  "reasoning_effort": "high",
  "max_turns": 1,
  "timeout_ms": 30000,
  "messages": [{"role": "user", "content": "..."}],
  "tools": []
}
```

**Read 响应格式（JSON，主要字段）：**

```json
{
  "content": "LLM 响应内容",
  "tool_calls": [],
  "stop_reason": "end_turn",
  "tokens_used": 1234,
  "input_tokens": 1000,
  "output_tokens": 234
}
```

**底层实现：** 每次 Write 是一次 LLM 调用：API 驱动发一个 HTTP 请求，CLI 驱动运行一次外部程序。两者都可以通过 context 取消（例如 `rnix kill`）。

### 2.3 Cursor CLI 驱动

`cursor-cli` 驱动与 `claude-cli` 的差异：

- 运行 Cursor 的 `agent --print` 命令，通过标准输入传入 prompt
- 没有系统提示词参数，系统提示词以 `[System Instructions]` 标记包裹后放在 prompt 前面
- 忽略 `max_turns` 和 `reasoning_effort`

**Provider 选择：** 通过 `--provider` CLI flag 或 agent.yaml 的 `models.provider` 字段指定。

### 2.4 /dev/fs — 宿主文件系统设备

**路径解析：** `/dev/fs/path/to/file` → subpath = `/path/to/file`。工具参数中的相对路径相对于进程的工作目录解析。

**只读打开：** 读取文件描述符即返回文件内容。

**读写打开：** 写入一个 JSON 请求，再读取结果：

```json
{"op": "read", "offset": 1, "limit": 200}
{"op": "edit", "old_string": "foo", "new_string": "bar", "replace_all": false}
{"op": "glob", "pattern": "**/*.go"}
{"op": "grep", "pattern": "TODO", "output_mode": "content"}
{"content": "新的文件内容"}
```

| 工具 | 参数 |
|------|------|
| `Read` | `path`、`offset`、`limit` |
| `Write` | `path`、`content` |
| `Edit` | `path`、`old_string`、`new_string`、`replace_all` |
| `Glob` | `pattern`、`path`、`head_limit`（默认 100） |
| `Grep` | `pattern`、`path`、`output_mode`（`content` / `files_with_matches` / `count`）、`case_insensitive`、`glob`、`context`、`head_limit` |

写入仅限工作目录，部分凭据和配置路径会以 `PERMISSION` 拒绝。见[安全](/zh/guide/security#文件访问)。

### 2.5 /dev/shell — Shell 执行设备

**Write 请求格式（`Bash` 参数）：**

```json
{"command": "go test ./...", "timeout": 300}
```

- `command` 用 `sh -c` 在进程的工作目录中执行，使用当前用户的权限。
- `timeout` 单位为秒，最大 600。默认 120 秒，可用全局 `config.yaml` 的 `shell.command_timeout_seconds` 修改。
- 非零退出以 `exit_code: N` 写在输出中，不算设备错误。
- 输出超过 30,000 个字符时，返回内容的中间部分会被截去。
- 部分破坏性命令会被拒绝，环境变量中不包含 Rnix 自己的 API key。见[安全](/zh/guide/security)。

### 2.6 /proc/{pid}/ — 动态进程信息

**只读文件系统** — Write 操作返回 `PERMISSION` 错误。

**子路径：**

| 子路径 | 格式 | 内容 |
|--------|------|------|
| `/proc/{pid}/status` | JSON | 进程状态快照 |
| `/proc/{pid}/intent` | 纯文本 | 原始意图字符串 |
| `/proc/{pid}/context` | 纯文本 | 上下文摘要：各角色的消息数、系统提示词长度、最后一条消息的开头 |

**`/proc/{pid}/status` JSON 格式：**

```json
{
    "pid": 1,
    "ppid": 0,
    "state": "running",
    "intent": "分析代码",
    "skills": ["code-analysis"],
    "tokens_used": 456,
    "elapsed_ms": 3200,
    "allowed_devices": ["/dev/fs", "/dev/shell"]
}
```

设置了 `reasoning_effort`、`context_budget` 和 `denied_devices` 时，也会包含这些字段。

**快照语义：** 内容在 Open 时生成快照，后续 Read 读取快照数据。

### 2.7 /dev/memory/commit — 持久化记忆设备

把知识存入两个作用域之一：`memory`（项目级，默认）和 `global_memory`（全局级）。新内容在保存前经过扫描。见[记忆系统](/zh/guide/memory-system)。

**Write 请求格式（JSON）：**

```json
{
  "action": "add|replace|remove|snapshot|capacity",
  "target": "memory|global_memory",
  "content": "知识条目文本",
  "old": "待替换/删除的现有条目",
  "new": "替换后的新文本"
}
```

**操作：** `add` — 追加知识条目；`replace` — 替换旧→新；`remove` — 删除匹配条目；`snapshot` — 读取所有条目；`capacity` — 检查剩余容量。

**Read 响应：** JSON，包含 `ok`，并视操作包含 `message`、`error`、`snapshot`、`used` 和 `limit`。

### 2.8 /dev/memory/recall — 知识搜索设备

只读搜索历史会话和已保存的知识。

**Write 请求格式（JSON）：**

```json
{
  "query": "搜索关键词",
  "max_results": 20,
  "summarize": false
}
```

**Read 响应：** 返回包含全部查询词的条目，最新的在前。`summarize: true` 时，另由 LLM 把结果浓缩为简短摘要。

### 2.9 /dev/memory/profile — 用户画像设备

管理用户画像（角色、偏好、专业领域）。操作与 `/dev/memory/commit` 相同，但没有 `target`。仅在 `memory.user_profile.enabled` 开启（默认）时存在。

**Write 请求格式（JSON）：**

```json
{
  "action": "add|replace|remove|snapshot|capacity",
  "content": "用户偏好或画像条目",
  "old": "现有条目",
  "new": "替换后的内容"
}
```

### 2.10 /dev/tasks — 任务管理设备

同一项目的进程共用的任务列表。任务保存在内存中，daemon 停止后丢失。

| 工具 | 参数 |
|------|------|
| `TaskCreate` | `subject`、`description`、`status`、`owner`、`addBlocks`、`addBlockedBy` |
| `TaskUpdate` | `id` 加上要修改的字段 |
| `TaskList` | `status`（可选，用于过滤） |
| `TaskGet` | `id` |

状态：`pending`、`in_progress`、`completed`、`deleted`。

### 2.11 /dev/tty — 交互式用户问答设备

让智能体在执行过程中向用户提出 1–4 个问题。调用会阻塞直到用户回答，5 分钟后以 `TIMEOUT` 失败。

**Write 请求格式（JSON）：**

```json
{
  "questions": [
    {
      "question": "你倾向哪种方案？",
      "options": ["方案 A", "方案 B"],
      "multi_select": false
    }
  ]
}
```

### 2.12 /dev/skills/manage — 动态技能管理设备

让智能体在项目的 `.rnix/skills/` 目录中创建、修改或删除技能。仅在全局 `config.yaml` 设置了 `memory.skills.dynamic_manage: true` 时存在。

**Write 请求格式（JSON）：**

```json
{
  "action": "create|patch|delete",
  "name": "skill-name",
  "description": "技能的用途",
  "allowed_tools": "Read Bash",
  "body": "# Markdown 格式的技能说明"
}
```

`allowed_tools` 不能包含调用进程自己无权使用的工具。

### 2.13 /dev/web — Web 访问设备

| 工具 | 参数 | 说明 |
|------|------|------|
| `WebFetch` | `url`、`prompt` | 抓取页面并把 HTML 转为 Markdown。提供 `prompt` 时，由 LLM 按要求提取内容 |
| `WebSearch` | `query`、`allowed_domains`、`blocked_domains`、`max_results`（1–20，默认 5） | 搜索网页。见 [Web 搜索](/zh/guide/web-search) |

抓取的页面缓存 15 分钟。`http` 地址会升级为 `https`。跳转到其他域名时只报告、不跟随。默认拒绝本机和内网地址，见[安全](/zh/guide/security#网络访问)。

### 2.14 /dev/lsp — LSP 代码智能设备

语言服务器协议集成，提供代码智能。默认服务端为 `gopls`；为 daemon 设置 `RNIX_LSP_COMMAND` 环境变量可换用其他服务端。

**参数：** `operation`、`filePath`、`line`、`character`、`query`、`item`。

**操作：** `goToDefinition`、`findReferences`、`hover`、`documentSymbol`、`workspaceSymbol`、`goToImplementation`、`prepareCallHierarchy`、`incomingCalls`、`outgoingCalls`。

### 2.15 /dev/cron — 定时任务设备

管理定时重复执行的任务。触发时启动一个新的智能体进程。

**`CronCreate` 参数：**

| 参数 | 默认值 | 说明 |
|------|------|------|
| `schedule` | — | 5 段 cron 表达式、`@every <时长>`，或 `@hourly` / `@daily` / `@weekly` / `@monthly` |
| `prompt` | — | 所启动进程的意图 |
| `agent` | `stem` | 使用的 Agent |
| `durable` | `false` | 是否跨 daemon 重启保留 |

非 durable 的任务在 daemon 停止时丢失，并在 7 天后过期。任务最多 50 个。同一任务的上一次运行尚未结束时，跳过本次触发。`CronList` 列出任务，`CronDelete` 按 `id` 删除。

### 2.16 /dev/intent — 意图设备

把目标分解为子任务树并执行。见[意图系统](/zh/guide/intent-system)。

| 工具 | 参数 |
|------|------|
| `IntentDecompose` | `intent`、`model`、`provider`、`auto_start` |
| `IntentStatus` | `intent_id` |
| `IntentConfirm` | `intent_id` |
| `IntentExecute` | `intent_id` |

用 `Agent` 工具启动的子进程不能使用此设备。

### 2.17 Agent 和 Skill 定义

Agent 和 Skill 由 `AgentLoader` 和 `SkillLoader` 直接从文件系统读取，不通过 VFS 设备。见 [Agent 与 Skill 清单](/zh/reference/agents-skills)。

**Agent 目录结构：**

```
agents/{agent-name}/
├── agent.yaml        # Agent 配置清单
└── instructions.md   # Agent 角色指令（系统提示词）
```

**Skill 目录结构：**

```
skills/{skill-name}/
└── SKILL.md          # Skill 定义（YAML frontmatter + Markdown body）
```

### 2.18 VFSFile 接口和 OpenFlag 枚举

所有设备驱动必须实现 `VFSFile` 接口：

```go
type VFSFile interface {
    Read(length int) ([]byte, error)
    Write(ctx context.Context, data []byte) error
    Close() error
    Stat() (FileStat, error)
}
```

**VFSFileFactory 签名：**

```go
type VFSFileFactory func(subpath string, flags OpenFlag, workDir string) (VFSFile, error)
```

`workDir` 是打开设备的进程的工作目录。

**工具定义：** 驱动通过实现 `ToolDescriptor` 向 LLM 提供工具：

```go
type ToolDescriptor interface {
    ToolDefs() []ToolDef
}
```

`ToolDef` 包含工具的名称、说明和参数，并标明它是否只读、是否可以并发、是否有破坏性、结果的最大长度，以及是否只在需要时（通过 `ToolSearch`）加载。

**OpenFlag 枚举：**

| 常量 | 值 | 说明 |
|------|-----|------|
| `O_RDONLY` | `0` | 只读 |
| `O_WRONLY` | `1` | 只写 |
| `O_RDWR` | `2` | 读写 |

### 2.19 FD 分配规则

- **起始值：** 3（0/1/2 预留给 stdin/stdout/stderr）
- **分配方式：** 每进程独立 `fdTable`，内部 `nextFD` 计数器单调递增
- **作用域：** 每个 `Process` 拥有独立的 `FDTable`
- **释放：** `Close` 从 `fdTable` 中原子移除 FD；进程退出时 `CloseAll` 关闭所有打开的 FD

---
