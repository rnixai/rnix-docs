## 4. CLI 命令参考

### 4.1 全局 Flags

| Flag | 短选项 | 类型 | 说明 |
|------|--------|------|------|
| `--json` | — | `bool` | JSON 格式输出 |
| `--verbose` | `-v` | `bool` | 详细输出 |
| `--quiet` | `-q` | `bool` | 静默输出 |
| `--model` | `-m` | `string` | 使用的 LLM 模型（如 `sonnet`/`opus`/`haiku`） |
| `--provider` | — | `string` | LLM 提供商覆盖（参见 `providers.yaml`） |
| `--fallback-model` | — | `string` | 覆盖 agent 降级模型（为空 = 使用 agent manifest） |
| `--fallback-provider` | — | `string` | 覆盖 agent 降级提供商（为空 = 与主提供商相同） |
| `--reasoning-effort` | — | `string` | 透传给提供商的推理强度（如 `low`/`medium`/`high`）；为空时使用提供商默认。详见 [LLM 提供商 › 推理强度](/zh/guide/llm-providers#reasoning-effort) |

**输出模式优先级：** `--json` > `--quiet` > `--verbose` > 默认

所有子命令都接受这些 flag。`rnix daemon`、`rnix config show` 和 `rnix heartbeat status` 始终输出文本，加了 `--json` 也一样。加 `--quiet` 时 `rnix -i` 不输出任何内容，请看它的退出码。

`rnix --version` 打印版本号，`rnix completion <bash|zsh|fish|powershell>` 打印 shell 补全脚本。

**`rnix` 命令的退出码：**

| 退出码 | 含义 |
|------|------|
| `0` | 成功 |
| `1` | 命令失败。进程被挂起时，`rnix -i` 也返回 `1` |
| `2` | 参数错误、未知的 flag 或命令，或在正式开始前就出错 |
| `130` | 第二次按 `Ctrl+C` 结束了命令，或脚本被中断 |

[`wait`](#rnix-wait)、`compose` 和 [`doctor`](#rnix-doctor) 另有退出码，见各自章节。

### 4.2 rnix -i \<intent\> — 根命令

```
用法: rnix -i <intent> [flags]
```

daemon 未运行时会自动启动。意图通过 `-i`/`--intent` flag 传入，**而非**位置参数——根命令拒绝位置参数。不带 `-i` 时，`rnix` 打印帮助。

**私有 Flags：**

| Flag | 短选项 | 类型 | 默认值 | 说明 |
|------|--------|------|--------|------|
| `--intent` | `-i` | `string` | `""` | 用于 spawn 智能体的意图字符串 |
| `--max-steps` | — | `int` | `0` | 最大推理步数（`0` = 不限制） |
| `--agent` | — | `string` | `""` | Agent 定义名称 |
| `--tools` | — | `string` | — | 智能体只能使用的工具名，用逗号分隔，如 `Read,Grep`。CLI 类提供商会忽略它 |
| `--dashboard` | — | `bool` | `false` | spawn 智能体后打开 dashboard |
| `--parent` | — | `uint` | `0` | 将 spawn 出的进程挂到该父 PID 之下（未指定时回退到 `$RNIX_PARENT_PID`）。 |

全局 `--model`/`--provider`/`--reasoning-effort` flag（见 4.1 节）同样适用于根命令。

**`--parent` / `RNIX_PARENT_PID`——把外部 spawn 的进程挂到进程树上。** 默认情况下，从运行中的 Rnix 进程之外 spawn 的进程会成为进程树的一个根节点。传入 `--parent <pid>`（或为会 shell 调用 `rnix` 的工具导出 `RNIX_PARENT_PID=<pid>`）可将其改挂到指定父 PID 之下，从而让 Dashboard 展示正确的父子血缘，spawn 深度限制也照常生效。该 flag 的优先级高于环境变量。

**默认输出示例：**

```
[kernel] spawning PID 1 (uuid: …0a1b2c, deepseek/deepseek-flash)...
[agent/1] step 1: /dev/fs → # Rnix  An operating system for AI agents...
[agent/1] step 2: 分析结果内容...
══ Result ══════════════════════════════════════════════════════════════════════
  分析结果内容...
════════════════════════════════════════════════════════════════════════════════
[kernel] PID 1 exited(0) | deepseek/deepseek-flash | tokens: 1234 | elapsed: 6.2s
```

每完成一步打印一行。`--verbose` 还会在每步开始时提示（`reasoning step 1...`）。超过 20 行的结果在屏幕上会被截短，要看全文请用 `--json`。

`Ctrl+C` 向进程发送 SIGTERM 并等它结束；再按一次立即离开，退出码为 `130`。

**示例：**

```bash
rnix -i "analyze ./README.md"
rnix -i "refactor error handling in main.go"
rnix -i "analyze project structure" --json
rnix -i "review the README" --tools Read,Grep
```

**JSON 成功响应：**

```json
{"ok": true, "data": {"pid": 1, "result": "...", "tokens_used": 1234, "elapsed_ms": 6200, "exit_code": 0}}
```

**JSON 错误响应：**

```json
{"ok": false, "error": {"code": "ERROR", "message": "...", "device": "/dev/llm"}}
```

进程被挂起时，code 为 `SUSPENDED`，并带上 `pid` 和 `uuid`，可用 `rnix resume <uuid>` 继续：

```json
{"ok": false, "error": {"code": "SUSPENDED", "message": "...", "device": "/dev/llm", "pid": 1, "uuid": "..."}}
```

使用 `--json` 时，每完成一步会先输出一行 JSON 对象，上面的响应始终是最后一行。

### rnix daemon — Daemon 管理 {#rnix-daemon}

```
用法: rnix daemon [command]
子命令:
  start     若 daemon 未运行则启动它
  status    显示 daemon 状态（运行状态、版本、socket 路径、进程数、提供商）
  stop      停止运行中的 daemon
```

**`rnix daemon status` 输出示例：**

```
status:  running
version: 0.20.0
commit:  cd9c568
built:   2026-12-26T07:23:57Z
socket:  /run/user/1000/rnix/rnix.sock
procs:   1 active / 3 total
```

后面的 `providers:` 列表显示每个 LLM 提供商的健康状态和驱动。daemon 未运行时只输出 `status: stopped` 和 socket 路径。

**`rnix daemon start`** 输出 `daemon started` 或 `daemon is already running`，随后显示状态。

**`rnix daemon stop`** 输出 `daemon stopped` 或 `daemon is not running`。停止前会先挂起并保存运行中的进程，最多需要一分钟；daemon 再次启动后它们会继续执行。

没有连接、没有未结束的进程（运行中或已挂起）、也没有定时任务时，daemon 会在 60 秒后自行退出。

### 4.3 rnix ps — 进程列表

```
用法: rnix ps [flags]
参数: 无
```

**可用标志：**

| 标志 | 说明 |
|------|------|
| `-a`, `--all` | 显示所有进程，包括已完成/已终止的进程（活跃 + 历史） |
| `-v`, `--verbose` | 显示额外列（PPID、退出原因、意图） |
| `-q`, `--quiet` | 每行输出一个 PID |
| `--json` | 输出结构化 JSON |
| `--uuid` | 显示 UUID 列（使用 `-a` 时自动启用） |

**默认模式 — 表格格式：**

```
  PID   STATE       SKILL                     TOKENS   ACTIVE           ELAPSED
─────   ─────────   ───────────────   ──────────────   ─────────────   ────────
    1   running     code-analysis              1,456   1s/4                3.2s

1 active, 1 total
```

- 进程设有 token 预算时，**TOKENS** 显示为 `已用/上限`。有进程设了费用上限时，会多出 **COST** 列。
- **ACTIVE** 显示距上次活动的时间和累计工具调用次数（`1s/4`）。已挂起的进程显示 `— (susp)`。
- 终端较窄（不足 80 列）时会隐藏部分列；较宽（120 列以上）时还会显示意图。

**--all — 包含历史进程：**

```
$ rnix ps -a
  PID   UUID      STATE       SKILL                     TOKENS   ACTIVE           ELAPSED
─────   ───────   ─────────   ───────────────   ──────────────   ─────────────   ────────
    1   …0a1b2c   running     code-analysis              1,456   1s/4                3.2s
    2   …0d3e4f   dead        —                        12,300   —                   8.5s

1 active, 1 dead, 2 total
```

UUID 列只显示末 6 位。需要完整 UUID 时（例如用于 `rnix resume`）请用 `--json`。`rnix ps` 不会启动 daemon；daemon 停止时，`-a` 从磁盘读取历史。

**--verbose — 含额外字段：** 增加 PPID、EXIT（退出原因）和 INTENT 列。

**--quiet — 逐行 PID：**

```
1
2
```

**--json — 结构化 JSON：**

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
        "intent": "分析代码",
        "skills": ["code-analysis"],
        "tokens_used": 456,
        "elapsed_ms": 3200,
        "provider": "deepseek",
        "model": "deepseek-flash"
      }
    ]
  }
}
```

已结束和已挂起的进程还会带上 `suspend_reason`（如 `quota_exhausted`、`loop_detected`、`context_full`）、`exit_reason` 和 `exit_code`（同时 `exit_code_set: true`），可据此查看进程为何结束，包括额度耗尽这类异步发生的驱动错误。

**无活跃进程时：** `No active processes.`

### 4.4 rnix kill \<pid\> — 进程终止

```
用法: rnix kill <pid>
参数: <pid> — 进程 ID（十进制数字，恰好 1 个参数）
信号: 固定发送 SIGTERM(1)
```

子进程会一起停止。已挂起的进程同样可以终止。

**成功输出：**

```
[kernel] PID 1: signal sent (SIGTERM)
```

### rnix wait \<pid\> — 阻塞至进程退出 {#rnix-wait}

阻塞直到目标进程进入终态（`Zombie` / `Dead`），然后把它的退出码作为本命令自身的退出码传出。这让"先 spawn 再轮询"式的编排可以直接走 shell 通道，而无需解析 `rnix ps` 输出。已结束的进程（含从历史中找到的、已被 reap 的进程）会立即返回。

```
用法: rnix wait <pid> [--timeout <duration>] [--json]
参数: <pid> — 进程 ID（正整数，恰好 1 个参数）
```

| Flag | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--timeout` | `string` | `""` | 限定等待时长（Go duration，如 `30s`、`2m`）。超时后命令以 `124` 退出（沿用 GNU `timeout` 惯例），目标进程保持原样不受影响，因此同一个 PID 可以反复 wait 以持续轮询。必须为正值；省略即永久等待。 |
| `--json` | `bool` | `false` | 输出结构化 JSON（`pid` / `exit_code` / `exit_reason` / `timed_out`）。 |

**退出码：** 目标进程的退出码（终态）／ `124`（超时）／ `1`（参数错误、NOT_FOUND 或 daemon 未运行）。

`wait` **不会**自动启动 daemon：新启动的 daemon 里没有可等待的进程，因此 daemon 未运行时直接判为硬失败。被挂起（Suspended）的进程不会让 wait 完成（遵循 Unix `wait(2)` 语义：wait 会跨 suspend/resume 持续阻塞）；这种情况用 `--timeout` 来兜底。

**成功输出：**

```
PID 1 exited with code 0 (completed)
```

**JSON 输出：**

```json
{"ok": true, "data": {"pid": 1, "exit_code": 0, "exit_reason": "completed", "timed_out": false}}
```

**示例：**

```bash
rnix wait 1                  # 阻塞至 PID 1 退出，并传出其退出码
rnix wait 1 --timeout 30s    # 30s 后放弃（退出 124），保留 PID 1 继续运行
rnix wait 1 --json           # 机器可读结果
```

### 4.5 rnix strace \<pid\> — Syscall 追踪

```
用法: rnix strace <pid>
参数: <pid> — 进程 ID（恰好 1 个参数）
```

对已结束的进程，输出的是已记录的事件。

**三种输出模式：**

**默认模式 — 格式化追踪行：**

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

**注解标记：**

- `← LLM call` — 参数中带有 `/dev/llm/` 设备的操作
- `← slow op` — 耗时超过 1 秒的操作

**--verbose — 完整参数和结果**

**--json — 逐行 JSON（SyscallEventWire 结构）：**

```json
{"timestamp_ms": 13, "pid": 1, "syscall": "Open", "args": {"flags": 2, "path": "/dev/llm/deepseek"}, "result": 3, "duration_ms": 1.0}
```

**--raw — 原始 LLM 请求/响应捕获：**

回放为进程的每次 LLM 调用所记录的原始请求与响应——API 类提供商为 HTTP 请求/响应，CLI 类提供商为完整的命令调用与输出。可用于确认究竟向模型发送了什么（prompt、参数、推理强度）。附加步骤号可检视单次调用。捕获中的凭证已脱敏。

```bash
rnix strace <pid> --raw                  # 所有已捕获的 LLM 调用
rnix strace <pid> --raw --step 3         # 单个推理步骤
rnix strace <pid> --raw --uuid <uuid>    # 定位已被 reap 的进程
```

`--uuid <uuid>` flag 用显式进程 UUID 覆盖 PID 解析，使 `--raw` 能定位已被 reap（PID 已不在进程表中）的进程。

对运行中和已结束的进程均适用（捕获随进程历史持久化）。详见 [调试 › 原始 LLM I/O](/zh/guide/debugging#raw-llm-io)。

**SIGINT 行为：** 仅 detach 追踪，不影响被追踪进程。

### 4.6 rnix version — 版本信息

```
用法: rnix version
```

**默认输出：**

```
rnix v0.20.0
commit:  cd9c568
built:   2026-12-26T07:23:57Z
```

用改动过的源码构建时，`dirty` 为 true，commit 以 `+dirty` 结尾。没有版本信息的构建显示 `v0.0.0`。

**JSON 输出：**

```json
{"ok": true, "data": {"version": "0.20.0", "git_commit": "cd9c568", "build_date": "2026-12-26T07:23:57Z", "dirty": false}}
```

### 4.7 JSON 响应格式

`--json` 输出使用下面的 `JSONResponse` 包装。例外：`doctor`、`intent status`、`intent list` 和 `apply --update` 直接输出数据，不加包装；`strace`、`log` 等流式命令每行输出一个 JSON 对象。

```go
type JSONResponse struct {
    OK    bool `json:"ok"`
    Data  any  `json:"data,omitempty"`
    Error any  `json:"error,omitempty"`
}
```

**成功时：** `ok=true`，`data` 包含命令特定数据

**失败时：** `ok=false`，`error` 包含 `message`，并视命令带有以下部分字段：

```go
type jsonErrorData struct {
    Code    string `json:"code"`
    Message string `json:"message"`
    Syscall string `json:"syscall,omitempty"`
    Device  string `json:"device,omitempty"`
    PID     uint64 `json:"pid,omitempty"`  // 被挂起的进程
    UUID    string `json:"uuid,omitempty"` // 被挂起的进程
}
```

### 4.8 rnix init — 配置初始化

初始化全局配置（`~/.config/rnix/`）和项目配置（`.rnix/`）目录。

```
用法: rnix init
参数: 无
```

| Flag | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--with-mcp-examples` | `bool` | `false` | 在 `~/.config/rnix/` 中生成包含 Playwright MCP 示例服务器的 `mcp.yaml` |

**行为：**

1. **全局初始化** — 创建 `~/.config/rnix/` 及子目录 `agents/`、`skills/`，解压内嵌的智能体和技能，生成默认 `providers.yaml`、`config.yaml` 和 `init.yaml`
2. **项目初始化** — 在当前工作目录创建 `.rnix/` 及子目录 `agents/`、`skills/`、`data/`、`state/`，以及初始 `config.yaml`

如果目录已存在，则跳过对应步骤并输出提示信息。

**示例：**

```
$ rnix init
initialized global config: /home/user/.config/rnix
initialized project config: /path/to/project/.rnix
```

### 4.9 rnix top — 实时进程监控

交互式 TUI，实时显示进程树、状态和资源消耗。

```
用法: rnix top
参数: 无
```

**显示内容：** 全屏交替屏 TUI，包含摘要栏（活跃数量、总 token、运行时间）和进程表，显示 PID、PPID、STATE、AGENT、TOKENS、ELAPSED 列。进程根据父子关系以树形层级展示。

**快捷键：**

| 按键 | 操作 |
|-----|------|
| `q` / `Ctrl+C` | 退出 |
| `j` / `Down` | 光标下移 |
| `k` / `Up` | 光标上移 |
| `Enter` | 在 dashboard 中打开选中进程 |
| `K` | 终止选中进程 (SIGTERM) |

**刷新频率：** 500ms 轮询间隔。需要 daemon 正在运行。

### 4.10 rnix log \<pid\> — 推理日志查看器

流式查看运行中智能体的推理日志，按类别分为 `[think]`、`[tool]` 和 `[output]`。

```
用法: rnix log <pid>
参数: <pid> — 进程 ID（恰好 1 个参数）
```

**标志：**

| 标志 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `--filter` | `string` | `""` | 按日志类别过滤（`think`、`tool`、`output`） |

**示例：**

```
$ rnix log 5
[rnix log] attached to PID 5

[  0.123] [think]  Analyzing the project structure...
[  1.456] [tool]   /dev/fs → # Rnix
[  3.789] [output] The project has 3 modules...
```

按 `Ctrl+C` 可断开连接，不影响被追踪的进程。

### 4.11 rnix gdb \<pid\> — 交互式调试器

附加到运行中的智能体进程，进入交互式调试会话。实时接收系统调用事件和推理日志。

```
用法: rnix gdb <pid>
参数: <pid> — 进程 ID（恰好 1 个参数）
```

**交互命令：**

| 命令 | 描述 |
|------|------|
| `break syscall <name>` | 在特定系统调用处设置断点 |
| `break reasoning` | 在每次推理步骤前中断 |
| `break quality --pattern <pat>` | 当 LLM 输出匹配正则表达式时中断 |
| `break quality --eval <text>` | 当 LLM 输出不包含该文本时中断 |
| `break budget <tokens>` | 当 token 用量达到阈值时中断 |
| `delete <bp_id>` | 按 ID 删除断点 |
| `info breakpoints` | 列出所有断点（单独的 `info` 显示进程信息） |
| `continue` / `c` | 断点后继续执行 |
| `step [syscall\|reasoning]` | 运行到下一个系统调用（默认）或推理步骤 |
| `inspect context` | 显示上下文信息及 token 估计 |
| `set model <name>` | 覆盖 LLM 模型 |
| `set context append <text>` | 向上下文追加文本 |
| `set skills add <name>` | 为智能体添加技能 |
| `set env KEY=VALUE` | 为进程设置环境变量 |
| `record start` / `record stop` | 在会话中开始/停止录制 |
| `detach` / `quit` / `q` | 断开调试会话 |
| `help` / `h` | 显示命令列表 |

**示例：**

```
$ rnix gdb 1
[gdb] attaching to PID 1...
[gdb] attached to PID 1 (state=running, intent="Analyze code")
[gdb] tokens used: 456
[gdb] type 'help' for commands, 'detach' to disconnect

gdb> break syscall Write
[gdb] breakpoint 1 set
gdb>
[gdb] breakpoint hit: syscall breakpoint hit: Write
[gdb] breakpoint ID: 1
gdb> continue
[gdb] resumed
gdb> detach

[gdb] detached from PID 1
```

### 4.12 rnix dashboard — 可视化调试仪表盘

交互式 TUI 仪表盘，在多窗格布局中显示智能体树、时间线等信息。

```
用法: rnix dashboard [flags]
参数: 无
```

| 标志 | 类型 | 说明 |
|------|------|------|
| `--pid <pid>` | `uint` | 启动时选中该进程 |
| `--load <path\|record-id>` | `string` | 打开一份录制，离线回放 |
| `--follow` | `bool` | 始终选中最活跃的进程（按 `A` 切换）；不能与 `--load` 或 `--pid` 同时使用 |

**窗格**（用数字键切换）：

- `1` **树形** — 带有状态和 token 用量的进程树
- `2` **时间线** — 选中进程的事件和推理步骤
- `3` **热力图** — 上下文预算的使用情况
- `4` **详情** · `5` **意图** · `6` **安全** · `7` **追踪** · `8` **评估**

**主要按键：** `Tab` 切换窗格焦点，`z` 展开当前窗格，`p` 暂停选中的进程树，`r` 恢复进程，`f` 分叉已结束的进程（树形窗格），`L` 打开步骤检视器，`?` 列出全部按键，`q` 退出。详见 [Dashboard](/zh/guide/dashboard)。

### 4.13 rnix record — 执行录制

录制执行事件（系统调用、LLM 响应、上下文变更、状态转换），用于离线分析和时间旅行调试。`start` 和 `stop` 需要 daemon 正在运行，`list` 不需要。

```
用法: rnix record <start|stop|list> [pid]
子命令:
  start <pid>   开始录制指定进程的事件
  stop <pid>    停止录制并持久化到磁盘
  list          列出所有录制会话，以及有步骤记录的进程
```

**示例：**

```
$ rnix record start 1
Recording started for PID 1 (record-id: 1-1709856000)

$ rnix record stop 1
Recording stopped for PID 1 (42 events captured)

$ rnix record list
RECORD-ID            PID    STATUS       EVENTS   START                INTENT
1-1709856000         1      completed    42       2026-03-15 10:00:00  Analyze code
```

### 4.14 rnix replay \<record-id|uuid\> — 录制回放

加载已录制的执行轨迹并进入交互式回放会话。只读取本地文件，无需运行中的 daemon。除录制 ID 外，也可以传入进程 UUID 或其唯一前缀，逐步查看 Rnix 为每个进程记录的推理步骤。

```
用法: rnix replay <record-id|uuid>
参数: <record-id|uuid> — 录制标识符或进程 UUID（恰好 1 个参数）
```

**交互命令：**

| 命令 | 描述 |
|------|------|
| `next` / `n` | 前进一个事件 |
| `prev` / `p` | 后退一个事件 |
| `goto <seq_num>` | 按序列号跳转到事件 |
| `list` / `l` | 显示当前位置附近的事件 |
| `diff <seq1> <seq2>` | 比较两个时间点的上下文（仅限录制） |
| `fork` | 从当前位置分叉：`append`、`show`、`continue`、`cancel`。`continue` 需要 daemon 正在运行 |
| `info` / `i` | 显示录制摘要 |
| `quit` / `q` | 退出回放 |

**示例：**

```
$ rnix replay 42-1709856000
[replay] Loading record 42-1709856000...
[replay] PID: 42 | Intent: "Analyze code" | Events: 15 | Status: completed
[replay] Duration: 12s
[replay] Type 'help' for commands, 'quit' to exit

replay> next
```

### 4.15 rnix trace — 分布式追踪查看器

查看分布式追踪数据。每个顶层进程会生成一条追踪，子进程共用它；一次 compose 运行共用一条。数据从数据目录读取（默认 `~/.local/share/rnix/traces/`），无需 daemon。

```
用法: rnix trace [trace-id]
参数: [trace-id] — 可选的追踪标识符（0 或 1 个参数）
```

不带参数时列出所有可用追踪。带 trace-id 时显示完整的 span 树及时间和 token 用量。

**子命令：`rnix trace blame <trace-id>`**

分析分布式追踪以识别性能瓶颈和错误根因。显示关键路径分析、耗时/token 热点和错误传播链。

```
用法: rnix trace blame <trace-id>
参数: <trace-id> — 追踪标识符（恰好 1 个参数）
```

**示例：**

```
$ rnix trace
TRACE ID                            SPANS    DURATION  ROOT
──────────────────────────────────────────────────────────────────────
0f3a9c1e5b7d42688a1c3e5f7092b4d6        2      12.30s  analyzer

$ rnix trace 0f3a9c1e5b7d42688a1c3e5f7092b4d6
Trace: 0f3a9c1e5b7d42688a1c3e5f7092b4d6  |  2 spans  |  12.30s  |  4600 tokens

┌─ analyzer (PID 3)                      12.30s  3400 tok  ok
└─ writer (PID 4)                         5.10s  1200 tok  ok

$ rnix trace blame 0f3a9c1e5b7d42688a1c3e5f7092b4d6
```

### 4.16 rnix ctx-profile \<pid\> — 上下文用量分析器

分析运行中或僵尸态智能体进程的上下文。显示上下文分类（活跃/温热/冷/泄漏）、识别 token 消耗大户，并提供优化建议。

```
用法: rnix ctx-profile <pid>
参数: <pid> — 进程 ID（恰好 1 个参数）
```

需要运行中的 daemon（上下文数据存储在 daemon 内存中）。

**示例：**

```
$ rnix ctx-profile 1
$ rnix ctx-profile 1 --json
```

### 4.17 rnix ctx-growth \<pid\> — 上下文增长预测器

预测运行中智能体进程的 token 增长趋势。显示历史增长率、预测预算耗尽时间，并在剩余预算低于 20% 时显示告警状态。

```
用法: rnix ctx-growth <pid>
参数: <pid> — 进程 ID（恰好 1 个参数）
```

需要运行中的 daemon（token 历史记录存储在 daemon 内存中）。

**示例：**

```
$ rnix ctx-growth 1
$ rnix ctx-growth 1 --json
```

### 4.18 rnix compose — 多智能体编排

管理在 `.rnix/compose.yaml` 中定义的多智能体工作流。详见 [Compose](/zh/guide/compose)。

三个子命令都接受 `-f`、`--file`（默认 `.rnix/compose.yaml`）。

**子命令：`rnix compose up`**

解析 compose 文件和依赖关系，按 DAG 顺序启动所有智能体，并等待全部节点结束。

退出码：`0` 全部节点成功，`1` 有节点失败，`2` 文件无效或无法开始运行。

**子命令：`rnix compose down`**

停止由该 compose 文件启动、正在运行或已挂起的智能体，不影响其他进程。

**子命令：`rnix compose resume`**

恢复一个失败或被挂起的节点，然后运行依赖它的节点。其他节点不会重跑。

```
用法: rnix compose resume --node <name> [flags]
```

| 标志 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `--node` | `string` | — | 要恢复的 compose 节点（必填） |
| `--fork` | `bool` | `false` | 以新 UUID 的新进程继续 |
| `--from-step` | `int` | `0` | 从这一步继续（`0` = 最后一步） |
| `--dry-run` | `bool` | `false` | 只显示计划，不执行 |
| `--wait-timeout` | `duration` | `0` | 等待被恢复节点的最长时间（`0` = 不限制） |

**示例：**

```
$ rnix compose up
$ rnix compose up -f my-workflow.yaml
$ rnix compose resume --node writer
$ rnix compose resume --node writer --dry-run
$ rnix compose down
$ rnix compose down -f my-workflow.yaml --json
```

### 4.19 rnix suspend \<pid\> — 挂起智能体进程

挂起运行中的智能体进程。当前步骤会停下，进度保存到磁盘，进程进入 `Suspended` 状态。在你恢复或终止它之前，它会一直保持挂起，daemon 重启后也一样。

```
用法：rnix suspend <pid>
参数：<pid> — 进程 ID（恰好 1 个参数）
```

**成功输出：**

```
Process 1 suspended (checkpoint at step 3)
```

要暂停整个进程树，请在 Dashboard 中按 `p`。

### 4.20 rnix resume \<pid|uuid\> — 恢复进程

让被挂起或已结束（`Zombie` / `Dead`）的进程从保存的对话继续执行。进程会得到新的 PID。运行中的进程不能恢复。该命令需要 daemon 正在运行，执行后立即返回；可用 [`rnix wait`](#rnix-wait) 或 `rnix log` 跟踪进程。

```
用法：rnix resume [--fork] [--from-step N] [--new-input <text>] <pid|uuid>
参数：<pid|uuid> — 进程 ID 或 UUID（恰好 1 个参数）
```

| 标志 | 说明 |
|------|------|
| `--fork` | 恢复为一个**新** UUID，而非继承原 UUID。分叉进程会记录 `origin_uuid` 血缘链接，因此原 UUID 仍可独立恢复（Git 式探索）。 |
| `--from-step N` | 从第 `N` 步而不是最后一步继续。请与 `--fork` 一起使用：不加 `--fork` 时，有检查点的进程只能从检查点所在的步骤继续。`0` 表示最后一步。 |
| `--new-input <text>` | 在历史上下文恢复完成、继续推理之前，把这段文本作为新的一轮用户输入追加进去——在保留完整既往上下文的同时，用新的输入引导被恢复的进程。|

**成功输出：**

```
Process resumed: PID 5 (UUID 019746a0-1234-7000-8000-0000000a1b2c), continuing from step 3
```

PID 只适用于当前 daemon 知道的进程，UUID 始终可用。脚本和 supervisor 只有在挂起时才能恢复，且不能使用上述标志。完整的恢复/分叉模型与 Dashboard 血缘视图详见[进程恢复](/zh/guide/process-resume)。

### 4.21 rnix heartbeat — 心跳监控

心跳监控检查运行中的进程是否还有活动迹象。它只报告停滞的进程，不会停止它们。已挂起的进程会被跳过。

**子命令：`rnix heartbeat status`**

显示监控状态和当前停滞的进程。

```
用法：rnix heartbeat status
参数：无
```

```
Heartbeat Monitor: running
Check Interval: 30s
Total Stalled Detected: 0
No stalled processes.
```

### 4.22 rnix apply \<intent\> — 声明式意图分解

声明一个高层意图。系统将其分解为子意图树（Intent Tree），每个子意图映射到一个或多个智能体进程。在终端里会先列出子任务并询问是否执行；加 `--yes` 或 `--json`，或不在终端里时，直接执行。

```
用法: rnix apply <intent>
参数: <intent> — 意图字符串（恰好 1 个参数）
```

**标志：**

| 标志 | 简写 | 类型 | 默认值 | 描述 |
|------|------|------|--------|------|
| `--yes` | `-y` | `bool` | `false` | 跳过确认，立即开始执行 |
| `--update` | `-u` | `string` | `""` | 增量更新现有意图 |

使用 `--update` 时，将新子意图增量合并到现有意图树中，不会重新分解已完成的节点。

**示例：**

```
$ rnix apply "build a REST API for user management"
$ rnix apply "build a REST API" --yes
$ rnix apply "add comments feature" --update intent-1
```

### 4.23 rnix intent — 意图管理

用于管理声明式意图树的命令。

**子命令：`rnix intent status [intent-id]`**

显示意图树的当前状态：总体进度、每个节点的完成情况和活跃的智能体。不带参数时显示所有活跃意图。

```
用法: rnix intent status [intent-id]
参数: [intent-id] — 可选的意图标识符（0 或 1 个参数）
```

**子命令：`rnix intent list`**

以表格形式显示所有意图（活跃 + 已完成）。

```
用法: rnix intent list
参数: 无
```

**子命令：`rnix intent resume <intent-id>`**

继续执行状态为 `interrupted` 的意图，例如它被挂起或 daemon 停止之后。启动该意图的进程会被恢复，已完成的子任务不会重跑。

```
用法: rnix intent resume <intent-id>
参数: <intent-id> — 意图标识符（恰好 1 个参数）
```

**示例：**

```
$ rnix intent status
$ rnix intent status intent-1
$ rnix intent list --json
$ rnix intent resume intent-1
```

### 4.24 rnix skill — 技能包管理

从社区注册中心安装、更新和管理技能。

**子命令：`rnix skill install <name> [name...]`**

从社区技能注册中心下载并安装一个或多个技能。在项目内安装到 `.rnix/skills/`，否则安装到 `~/.config/rnix/skills/`。任一技能失败时退出码为 `1`。

```
用法: rnix skill install <name> [name...]
参数: 一个或多个技能名称（至少 1 个）
```

| 标志 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `--force` | `bool` | `false` | 即使已安装也强制安装 |
| `--global` / `-g` | `bool` | `false` | 无视 cwd，安装到用户作用域（`~/.config/rnix/skills/` 或 `~/.agents/skills/`） |
| `--shared` | `bool` | `false` | 安装到 agents 命名空间（`.agents/skills/`），与 agentskills.io 生态跨工具互通 |

**子命令：`rnix skill search [keyword]`**

在社区注册中心中按关键词搜索技能。不带参数时浏览所有可用技能。

```
用法: rnix skill search [keyword]
参数: [keyword] — 可选的搜索关键词（0 或 1 个参数）
```

**子命令：`rnix skill update [name...]`**

检查更新并从社区注册中心更新已安装的技能。不带参数时更新所有已安装的社区技能。每个技能在原来的安装位置更新。

```
用法: rnix skill update [name...]
参数: 零个或多个技能名称
```

**子命令：`rnix skill list`**

列出所有本地可用的技能，包括系统内置技能和社区安装的技能。

```
用法: rnix skill list
参数: 无
```

| 标志 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `--global` / `-g` | `bool` | `false` | 仅显示用户作用域下的技能（`~/.config/rnix/skills/` + `~/.agents/skills/`） |
| `--project` / `-p` | `bool` | `false` | 仅显示项目作用域下的技能（`<projectDir>/.rnix/skills/` + `<projectDir>/.agents/skills/`） |

`--global` 与 `--project` 互斥。

**示例：**

```
$ rnix skill install my-skill
$ rnix skill search code
$ rnix skill update
$ rnix skill list
```

### 4.25 rnix run \<script.ash\> — AgentShell 脚本运行器

读取并执行 AgentShell 脚本文件。支持 shebang（`#!/usr/bin/env -S rnix run`）直接执行。

```
用法: rnix run <script.ash> [args...]
参数: <script.ash> — 脚本文件路径（至少 1 个参数）；额外参数传递给脚本
```

**设置的环境变量：**

| 变量 | 描述 |
|------|------|
| `RNIX_SCRIPT_FILE` | 脚本文件的绝对路径 |
| `RNIX_SCRIPT_DIR` | 包含脚本的目录 |
| `RNIX_ARGS` | 所有脚本参数以空格连接 |
| `RNIX_ARG_0`、`RNIX_ARG_1`… | 按索引获取单个参数（从 0 开始） |

只有传了参数才会设置 `RNIX_ARGS` 和 `RNIX_ARG_*`。用 `Ctrl+C` 中断脚本时，脚本会暂停，`rnix` 以 `130` 退出，并打印恢复和终止它的命令。

**示例：**

```
$ rnix run deploy.ash
$ rnix run deploy.ash staging
$ rnix run deploy.ash -- --env staging  # 以 "-" 开头的参数写在 "--" 之后
$ ./deploy.ash  # 配合 shebang 和 chmod +x
```

### 4.26 rnix serve — OpenAI 兼容 HTTP 网关

启动 OpenAI 兼容的 HTTP 服务器，将已注册的 LLM 提供商公开为标准 API 端点。

```
用法: rnix serve
参数: 无
```

**标志：**

| 标志 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `--port` | `int` | `8080` | HTTP 监听端口 |

服务器绑定到 `127.0.0.1`（仅本地访问），从全局 `providers.yaml` 加载提供商，一直运行到被中断，关闭时最多等待 5 秒。

每个请求都要带上 `Authorization: Bearer <key>`。key 取自 `RNIX_SERVE_TOKEN`；没有设置时，每次运行会生成一个新 key 并打印出来。

端点：`POST /v1/chat/completions`（同步和 SSE 流式）和 `GET /v1/models`。`model` 参数支持 `provider:model` 格式。

**示例：**

```
$ rnix serve --port 3000
Serving 2 providers on http://127.0.0.1:3000
API key for this run: <key> (set RNIX_SERVE_TOKEN to keep the same key)
```

### 4.27 rnix agtest \<file-or-dir\> — 智能体行为测试 {#rnix-agtest}

运行以 YAML 文件定义的声明式智能体行为回归测试。

```
用法: rnix agtest <file-or-dir>
参数: <file-or-dir> — 单个 YAML 文件或包含 *.yaml 文件的目录（恰好 1 个参数）
```

**标志：**

| 标志 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `--dry-run` | `bool` | `false` | 仅解析和验证，不执行测试 |
| `--timeout` | `int64` | `60000` | 每个测试用例的全局超时时间（毫秒） |
| `--tier1` | `bool` | `false` | 强制执行 Tier1 纪律（`agtest.ValidateTier1`）：断言非空、只允许 `output` / `syscalls` 断言（禁止 `quality`）、且使用 `replay` provider。违反纪律的用例集会在执行前被拒绝。 |

**输出（文本模式）：**

```
[agtest] running 3 test case(s)...

  ✓ test-greeting (1.2s)
  ✗ test-analysis (3.5s)
    output: output does not contain "security"
      expected: security
      actual: ...
  - test-skip (skipped)

[agtest] 3 total, 1 passed, 1 failed, 1 skipped, 0 errors (4.7s)
```

**示例：**

```
$ rnix agtest tests/
$ rnix agtest test.yaml --dry-run
$ rnix agtest tests/ --timeout 120000 --json
$ rnix agtest tests/agtest/tier1/ --tier1        # PR 门禁纪律
```

**子命令：`rnix agtest import <uuid>`**

把一次已落盘的进程运行转成 Tier1 回归用例骨架——这是"失败 → 用例"工作流，用来闭合回归回路。它**直接从磁盘读取**进程的 `steps.jsonl` / `proc-info.json` / `events.jsonl`（无需 daemon），生成一对"用例文件 + 回放响应脚本"供人工 review。

```
用法: rnix agtest import <uuid> [--out <dir>]
参数: <uuid> — 完整 UUID、后 6 位短 ID（dashboard 的 `~xxxxxx` 惯例）或唯一前缀（恰好 1 个参数）
```

| 标志 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `--out` | `string` | `tests/agtest/imported` | 生成的用例 + 响应脚本的输出目录 |

生成的文件**故意不接入** Tier1 套件：用例里没有存活的 `assert:` 块（只有注释形式的建议），因此 `agtest.ValidateTier1` 会一直拒绝它，直到人工填入真实断言。短 ID / 前缀出现歧义匹配时会报错并列出候选，绝不静默取第一个。Review 通过后，把两个文件移入 `tests/agtest/tier1/` 并按下一个 `NN-slug` 序号重命名。

```bash
$ rnix agtest import a1b2c3                                  # 后 6 位短 ID
$ rnix agtest import a1b2c3d4-e5f6-4789-a012-3456789abcde    # 完整 UUID
$ rnix agtest import a1b2c3 --out /tmp/imported              # 覆盖输出目录
```

完整的两层框架与"失败转用例"工作流见 [测试 › 智能体行为回归（agtest）](/zh/guide/testing#agent-behavior-regression-agtest)。

### 4.28 rnix reputation \[agent\] — 智能体信誉评分

显示基于历史 SLA 评估结果的信誉评分。不带参数时以表格列出所有智能体。带智能体名称时显示详细信息。

```
用法: rnix reputation [agent]
参数: [agent] — 可选的智能体名称（0 或 1 个参数）
```

**表格输出（列表模式）：**

```
AGENT                SCORE  SUCCESS  AVG TOKENS  AVG DURATION  RECORDS  TREND
code-reviewer         0.85   92.0%       1,234        3200ms       15  improving
```

**详情输出（单个智能体）：**

```
Agent: code-reviewer
Score: 0.85
Success Rate: 92.0%
Avg Token Usage: 1,234
Avg Duration: 3200ms
Total Records: 15
Trend: improving
```

### 4.29 rnix lineage \<pid\> — 干细胞智能体分化谱系

显示从干细胞智能体到当前特化形态的完整分化路径。显示每个技能加载步骤的时间戳和触发原因。

```
用法: rnix lineage <pid>
参数: <pid> — 进程 ID（恰好 1 个参数）
```

**示例：**

```
$ rnix lineage 42
Lineage for PID 42

[1] 2026-03-15 10:00:00  initial differentiation
    Skills: code-analysis
    Trigger: "Analyze the code"
    Source: keyword-match

[2] 2026-03-15 10:01:30  progressive specialization
    Skills: code-analysis, testing
    Trigger: "Also write tests"
    Source: specialize
```

### 4.30 rnix topology — 协作拓扑

显示智能体协作拓扑和强化路径。

```
用法: rnix topology
参数: 无
```

**输出部分：**

- **NODES** — 智能体名称、信誉评分、连接数
- **EDGES** — 源/目标智能体、spawn 次数、消息数、总交互次数、强化标记
- **REINFORCED PATHS** — 系统识别的高频协作路径

**示例：**

```
$ rnix topology
Collaboration Topology (3 agents, 4 edges)

NODES:
AGENT                REPUTATION  CONNECTIONS
code-analyst               0.85            3

EDGES:
FROM                 TO                   SPAWN  MSG  TOTAL  REINFORCED
code-analyst         test-writer              5    2      7  *
```

### 4.31 rnix synergy — 技能协同组合

技能协同组合管理。

**子命令：`rnix synergy list`**

显示技能组合的历史性能数据。显示成功率、token 用量和推荐信息。

```
用法: rnix synergy list
参数: 无
```

**输出列：**

| 列名 | 描述 |
|------|------|
| SKILLS | 逗号分隔的技能组合 |
| SUCCESS | 成功率百分比 |
| AVG TOKENS | 平均 token 用量 |
| EXECUTIONS | 总执行次数 |
| VS SOLO | 与单独技能相比的成功率差异 |
| TOKEN GAIN | token 用量改进百分比 |
| STATUS | 如果推荐该组合则显示 `recommended` |

**示例：**

```
$ rnix synergy list
$ rnix synergy list --json
```

### 4.32 rnix immune — 自适应免疫安全

自适应免疫安全管理。

**子命令：`rnix immune status`**

显示免疫守护进程状态、行为档案、告警和被挂起的进程。

```
用法: rnix immune status
参数: 无
```

**输出内容：** 运行状态、档案数量、活跃监控器、威胁记忆、行为档案表（智能体模板、样本数、token 速率、持续时间、最后更新时间）、告警及修复操作、被挂起的进程列表。

**子命令：`rnix immune resume <pid>`**

恢复之前被挂起的进程。

```
用法: rnix immune resume <pid>
参数: <pid> — 进程 ID（恰好 1 个参数）
```

**子命令：`rnix immune similarity [agent-name]`**

显示智能体的能力相似度，列出具有相似技能档案的其他智能体。

```
用法: rnix immune similarity [agent-name]
参数: [agent-name] — 可选的智能体名称（0 或 1 个参数）
```

**子命令：`rnix immune forget [template]`**

从免疫威胁库中删除已学到的威胁签名。签名是从误报中学来时，用它纠正。

```
用法: rnix immune forget [template] [--metric <syscall>] | --all
```

| 参数 | 说明 |
|------|------|
| `--metric` | 只删除某个指标（syscall 名）的签名 |
| `--all` | 清空整个威胁库（无需 template 参数） |

威胁签名按项目分别存储并去重，超过 `threat_ttl_days`（默认 30）自动过期，总数上限为 `max_threats`（默认 500）。

**示例：**

```
$ rnix immune status
Immune Daemon: running (uptime: 5m30s)
Mode: enforce
Security: OK
Profiles: 3
Active Monitors: 2
Threat Memory: 0 signatures

$ rnix immune resume 42
$ rnix immune similarity code-analyst
$ rnix immune forget sa-orchestrator --metric Write
```

### 4.33 rnix config — 配置管理 {#rnix-config}

查看活跃的 daemon 配置。

```
用法: rnix config [command]
子命令:
  show    显示活跃的 daemon 配置
```

**子命令：`rnix config show`**

显示活跃的特性档案和各项特性 flag。优先连接运行中的 daemon；daemon 未运行时回退读取全局配置文件（`~/.config/rnix/config.yaml`）。

```
用法: rnix config show
参数: 无
```

**Daemon 运行时输出示例：**

```
Feature Profile: adaptive
  compaction:     true
  diff_memory:    true
  discover_skill: true
  immune:         false
  planning:       true
  replan:         true
  spawn:          true
  specialize:     true
  stem_matcher:   true
```

**Daemon 未运行时回退输出示例：**

```
Feature Profile: full (from config, daemon not running)
  compaction:     true
  diff_memory:    true
  discover_skill: true
  immune:         true
  planning:       true
  replan:         true
  spawn:          true
  specialize:     true
  stem_matcher:   true
```

Feature flag 始终按字母序列出。

> **注意**：特性档案可通过 `RNIX_FEATURE_PROFILE` 环境变量覆盖。详见[特性档案](/zh/guide/configuration#特性档案-feature-profile-)。

---

### 4.34 rnix mcp — MCP 服务器检查 {#rnix-mcp}

检查并验证运行中 daemon 上的 [Model Context Protocol](/zh/guide/mcp-integration)（MCP）服务器挂载。

```
用法：rnix mcp [command]
子命令：
  list           列出 daemon 上活动的 MCP 服务器挂载
  test <name>    探测某个已配置的服务器（connect → tools/list → resources/list → prompts/list）
  logs <name>    显示某个已挂载 MCP 服务器捕获的 stderr
  reload         重新读取 mcp.yaml 并刷新 daemon 的 MCP 注册表
```

**子命令：`rnix mcp list`**

列出 daemon 当前持有的 MCP 挂载。这是纯读操作：daemon 未运行时打印友好的空列表并以 `0` 退出（与 `rnix ps` 一致）。

```
用法：rnix mcp list
参数：无
```

**子命令：`rnix mcp test <name>`**

对 `mcp.yaml` 中声明的服务器执行一次性探测。探测会在 daemon 上启动一个全新 transport，依次走完四个阶段——`connect` / `tools_list` / `resources_list` / `prompts_list`——随后拆除，不在注册表中留下挂载。该命令**要求 daemon 处于运行状态**（transport 必须位于 daemon 的进程树中，以避免孤儿子进程），因此 daemon 未运行时以 `1` 退出。

```
用法：rnix mcp test <name>
参数：<name> — mcp.yaml 中的 MCP 服务器名（恰好 1 个参数）
```

**子命令：`rnix mcp logs <name>`**

打印某个已挂载 MCP 服务器子进程捕获的最近 256 行 stderr——当 MCP 工具开始失败时（例如 `npx error: ENOENT`、`chromium not found`）首先该查这里。与 `mcp list` 一样，这是纯读操作：daemon 未运行时打印提示并以 `0` 退出；未知/未挂载的服务器名以 `1` 退出，并附上可用服务器列表。

```
用法：rnix mcp logs <name>
参数：<name> — 已挂载的 MCP 服务器名（恰好 1 个参数）
```

**子命令：`rnix mcp reload`**

重新解析 `mcp.yaml` 并在不重启的情况下替换 daemon 的 MCP 服务器注册表。编辑 `mcp.yaml`（新增/删除/重新配置服务器）后运行此命令，让 `mcp test` 和后续挂载立即看到变更。它仅刷新查找表——已挂载的服务器不受影响。与 `mcp test` 一样，该命令**要求 daemon 处于运行状态**，因此 daemon 未运行时以 `1` 退出。损坏的 `mcp.yaml` 会保留原有注册表不变并报告解析错误。

```
用法：rnix mcp reload
参数：无
```

---

### 4.35 rnix check — 子系统诊断 {#rnix-check}

针对单个 rnix 子系统运行有针对性的环境/配置检查（目前为 `mcp`）。这与聚焦 LLM provider 健康的 `rnix doctor` 不同。

```
用法：rnix check [command]
子命令：
  mcp    验证 MCP 运行时前置条件（node、npx、可选 Chromium）
```

**子命令：`rnix check mcp`**

检查主机是否具备运行全局 `mcp.yaml` 中声明的 MCP 服务器所需的二进制。默认探测 `node` + `npx`；若任一服务器引用了 `playwright`，则额外探测 Chromium 安装（`npx playwright install chromium`）。报告 `pass` / `warn` / `fail` 状态——`fail` 以 `1` 退出。

```
用法：rnix check mcp
参数：无
```

---

### 4.36 rnix doctor — LLM Provider 健康诊断 {#rnix-doctor}

对 rnix 配置和每个已配置的 LLM provider 运行环境健康检查。这是 [`rnix check`](#rnix-check)（聚焦 MCP 等子系统前置条件）的 LLM provider 对应物。它报告 cwd、命令可达性、认证模式，并在带 `--probe` 时对每个 provider 触发一次 live `"Respond with hello."` 探测。报告 `pass` / `warn` / `fail` 状态。API Key 按 spawn 相同的规则从项目 `.env` 文件解析（`.env` → `.env.local` → `.env.{RNIX_ENV}` → `.env.{RNIX_ENV}.local`，再回退到 daemon 环境），只写在 `.env` 里的 key 也能找到。项目级提供商同样会被检查。

**退出码：** `0` 通过／`1` 失败／`2` 只有警告。

```
用法：rnix doctor [--probe] [--provider <name>] [--json]
```

| 标志 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `--probe` | `bool` | `false` | 对每个 provider 运行 live hello 探测（少量 token 用量；计费） |
| `--provider` | `string` | `""` | 仅检查指定名称的 provider（匹配 `providers.yaml`） |
| `--json` | `bool` | `false` | 机器可读输出 |

**示例：**

```bash
rnix doctor                    # 仅静态检查
rnix doctor --probe            # 包含 live hello 探测（计费）
rnix doctor --provider claude  # 检查单个 provider
rnix doctor --json             # 机器可读输出
```

---

### 4.37 rnix gc — 回收进程数据 {#rnix-gc}

删除超出保留策略的已结束进程数据（默认位于 `~/.local/share/rnix/`）。保留策略是 `~/.config/rnix/config.yaml` 中的 `gc.retention_days` 和 `gc.max_entries`；两者都没设时，进程数据永久保留。需要 daemon 正在运行。Running 和 Suspended 进程**永不**参与回收——gc 不会杀掉运行中的工作。批量操作（候选超过 100）会提示确认，除非提供 `--force` 或 `--json`。

```
用法：rnix gc [--dry-run] [--force] [--json]
```

| 标志 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `--dry-run` | `bool` | `false` | 预览候选而不删除 |
| `--force` | `bool` | `false` | 跳过批量删除（>100 条）的确认 |
| `--json` | `bool` | `false` | 输出 JSON（隐含 `--force`） |

**示例：**

```bash
rnix gc --dry-run        # 预览候选而不删除
rnix gc                  # 交互式清理
rnix gc --force          # 跳过确认
rnix gc --json           # 机器可读输出（隐含 --force）
```

---

## 10. VFS 路径扩展

### 10.1 /dev/llm/* — 多 Provider 设备

`providers.yaml` 中的每个 provider 注册为 `/dev/llm/<name>`。`rnix init` 会创建以下三个：

| 路径 | 驱动 | 说明 |
|------|------|------|
| `/dev/llm/deepseek` | `openai` | DeepSeek API（默认 provider） |
| `/dev/llm/claude` | `claude-cli` | Claude Code CLI |
| `/dev/llm/cursor` | `cursor-cli` | Cursor CLI |

可用以下驱动添加自己的 provider：`claude-cli`、`cursor-cli`、`qwen-cli`、`codex-cli`、`openai`（也用于 OpenAI 兼容 API）、`openai-responses`、`anthropic` 和 `gemini`。详见 [LLM 提供商](/zh/guide/llm-providers)。

### 10.2 /mnt/mcp/* — MCP 挂载点

Spawn 时自动挂载，格式 `/mnt/mcp/{pid}-{serverName}`。子路径映射到 MCP 协议操作（子路径见 [VFS 路径规范](/zh/reference/vfs)）。

### 10.3 /dev/memory/* — 记忆设备

智能体的持久知识管理，有三个子设备：

| 路径 | 工具 | 说明 |
|------|------|------|
| `/dev/memory/commit` | `MemoryCommit` | 写入持久知识条目（add/replace/remove/snapshot/capacity） |
| `/dev/memory/recall` | `MemoryRecall` | 检索历史对话和提取出的知识（只读） |
| `/dev/memory/profile` | `MemoryProfile` | 管理用户画像（角色、偏好、专长） |

请求格式详见 [VFS 路径规范](/zh/reference/vfs)。

### 10.4 /dev/tasks — 任务管理

智能体的任务列表，工具为 `TaskCreate`、`TaskUpdate`、`TaskList` 和 `TaskGet`。

### 10.5 /dev/tty — 向用户提问

智能体可在执行中用 `AskUserQuestion` 向用户提问，并等待回答。

### 10.6 /dev/skills/manage — 动态技能管理

智能体可用 `SkillManage` 创建、修改或删除技能。

### 10.7 /dev/web — 网页访问

`WebFetch` 抓取 URL 并把 HTML 转为 markdown；`WebSearch` 搜索网页，支持按域名过滤。

### 10.8 /dev/lsp — LSP 代码智能

通过语言服务器提供代码智能，支持 `goToDefinition`、`findReferences`、`hover`、`documentSymbol` 等操作。

### 10.9 /dev/cron — 定时任务

用 `CronCreate`、`CronList` 和 `CronDelete` 管理定时任务。任务触发时，会以配置的意图启动一个新的智能体进程。

---

## 11. 扩展类型参考

### 11.1 信号

| 常量 | 值 | 说明 |
|------|-----|------|
| `SIGTERM` | `1` | 终止信号（优雅关闭） |
| `SIGKILL` | `2` | 强制杀死 |
| `SIGINT` | `3` | 中断信号 |
| `SIGPAUSE` | `4` | 暂停推理循环 |
| `SIGRESUME` | `5` | 恢复推理循环 |

### 11.2 统一推理循环

LLM 每步自主选择下一步动作：`tool_call`、`plan`、`spawn`、`complete`、`specialize`、`discover_skill`、`replan` 或 `text`。`agent.yaml` 中的 `planning: true/false`（默认 true）控制是否提供规划能力。

熔断机制：连续 3 次相同的工具错误（超时为 8 次），或累计 6 次工具错误，进程就会结束。`NOT_FOUND` 和 `PERMISSION` 错误不计入，每次成功会减少累计次数。

### 11.3 进程退出码 {#process-exit-codes}

下表是智能体进程的退出码，[`rnix wait`](#rnix-wait) 返回的就是它。`rnix` 命令自身的退出码见 4.1 节。

| 退出码 | 原因 | 说明 |
|------|--------|------|
| `0` | `completed` | 正常完成 |
| `1` | `completed_with_N_failed_children` | 进程已完成，但有 N 个子进程失败 |
| `1` | `circuit_breaker: ...` | 工具错误过多 |
| `1` | `max steps exceeded` | 达到 `--max-steps` 上限 |
| `1` | `interrupted` | 进程被信号停止 |
| `1` | `no answer: ...` / `empty_llm_response` | 模型没有返回可用的回答 |
| `1` | 错误描述 | 其他错误 |
| `2` | `suspended: budget_exhausted` | 达到 token 或费用上限 |
| `2` | `suspended: loop_detected` | 同一动作反复得到相同结果（`loop_threshold` 的 2 倍） |
| `2` | `suspended: quota_exhausted` | 提供商额度用尽。提供商给出重置时间时到点自动恢复，否则需手动恢复 |
| `2` | `suspended: user_suspended` | 被用户挂起 |
| `2` | `suspended: daemon_shutdown` | daemon 已停止，再次启动后自动恢复 |
| `2` | `max_turns_reached` | CLI 类提供商的智能体用完了轮次，进程已结束 |
| `3` | `suspended: context_full` | 上下文已满，压缩后仍放不下 |

被挂起的进程会保留进度，可用 `rnix resume` 继续。
