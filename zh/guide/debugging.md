# 调试（strace 与 gdb）

Rnix 提供两个仿照 Unix 同名工具的调试命令：`strace` 显示进程做了什么，`gdb` 可以让进程停下来并查看内部状态。

---

## strace — 系统调用追踪

在任意终端追踪智能体的每一次 syscall：

```bash
$ rnix strace <pid>
[strace] attached to PID 1
[  0.013s] Open(flags=2, path="/dev/llm/claude") → 3    1ms  ← LLM call
[  5.214s] Write(fd=3, model="sonnet", reasoning_effort="", size=1234) → <nil>    5.20s  ← slow op
[  5.216s] Read(fd=3, length=1048576) → 892    2ms
[  5.217s] Open(flags=0, path="/dev/fs/src/main.go") → 4    1ms
[  5.218s] Read(fd=4, length=1048576) → 2048    1ms
[  5.218s] Close(fd=4) → <nil>    0µs
[strace] detached from PID 1 (process exited)
```

- **随时可用** — 运行中的进程实时显示事件，已结束的进程显示记录下来的事件。
- **标注** — `← LLM call` 表示打开 LLM 设备，`← slow op` 表示耗时超过一秒。
- **错误** — 失败的调用显示为红色，结果为 `err(...)`。终端不支持颜色时，该行以 `[ERR]` 开头。
- **不会拖慢智能体** — 终端来不及显示时会丢弃事件，并用一行 `EventsDropped` 给出丢弃的数量。
- **输出** — 参数超过 50 个字符会截断；`--verbose` 完整显示参数，并逐条显示流式响应的片段。`--json` 每行输出一个 JSON 对象。
- `Ctrl+C` 只结束追踪，进程继续运行。

---

## 原始 LLM I/O {#raw-llm-io}

`strace` 告诉你发生了一次 LLM 调用；`--raw` 则告诉你究竟发送和收到了什么。Rnix 会记录每次 LLM 调用的原始请求与响应：

- **API 类提供商** — HTTP 请求（URL、headers、body）与响应，`reasoning_effort`、`thinking_budget` 等参数原样可见。
- **CLI 类提供商** — 完整的命令（参数与 stdin），以及 stdout、stderr 和退出码。CLI 在一次调用中跑完整个会话，因此只有步骤 1 的一条记录。

```bash
$ rnix strace <pid> --raw            # 所有已捕获的 LLM 调用
$ rnix strace <pid> --raw --step 3   # 单个推理步骤
$ rnix strace <pid> --raw --uuid <uuid>   # 改用 UUID 指定进程
```

- headers 和命令参数中的凭证在写入前会脱敏，提示词和响应则原样保存。
- 记录默认开启，每条记录有大小上限。默认删除 30 天未写入的文件；合计超过 10 GB 时，从最旧的删起。
- **失败的调用同样会记录**，在响应上方显示一行 `⚠ outcome: error — <error>`。如果随后由 fallback 模型完成，该步骤就有两条记录。`--step` 显示最后一条，不带 `--step` 则两条都显示。
- 同样的记录也可在仪表盘 [步骤检视器](/zh/guide/dashboard#步骤检视器) 的 **Raw I/O** 中查看。

`raw_capture` 配置键见 [配置 › 原始请求记录](/zh/guide/configuration#raw-capture)。

---

## 编排退出码

运行子任务的进程，其退出码反映是否真的出了问题：

- 智能体已处理的工具错误不会让进程失败。
- 只要有子进程或子任务失败，父进程就以 1 退出，即使它完成了自己的工作。
- 反复的工具错误会以退出码 1 结束进程：同一工具连续三次出现同样的错误，或累计六次错误（每次成功会抵消一次）。超时的容忍度更高，连续八次才结束。「未找到」和「权限不足」属于答复而非故障，不计入。

因此 `rnix wait` 和 CI 任务可以信任退出码。

---

## gdb — 交互式调试器

附加到运行中的智能体，设置断点、单步执行，并在运行中修改它。

### 附加 / 分离

```
$ rnix gdb <pid>
[gdb] attaching to PID 1...
[gdb] attached to PID 1 (state=running, intent="Analyze code quality")
[gdb] skills: code-analysis
[gdb] tokens used: 1450
[gdb] type 'help' for commands, 'detach' to disconnect

gdb>
```

进程必须处于运行状态，每个进程同时只能有一个 gdb 会话。附加期间会不断显示 syscall 和推理日志。`detach`、`quit` 或 `Ctrl+C` 结束会话，清除你设置的断点，智能体继续运行。

### 断点类型

| 类型 | 语法 | 何时停下 |
|------|------|---------|
| **Syscall** | `break syscall Open` | 每次调用该 syscall 时 |
| **Reasoning** | `break reasoning` | 每个推理步骤之前 |
| **Quality** | `break quality --pattern <regex>` | 响应匹配该正则表达式时 |
| | `break quality --eval <text>` | 响应**不**包含该文本时 |
| **Budget** | `break budget 5000` | 进程用掉这么多 token 时，只触发一次 |

正则表达式和文本可以含空格，加不加引号都行。

```
gdb> break syscall Write
[gdb] breakpoint 1 set
gdb> continue
[gdb] resumed

[gdb] breakpoint hit: syscall breakpoint hit: Write
[gdb] breakpoint ID: 1
```

`info breakpoints` 列出断点，`delete <id>` 删除断点，`continue` 让停下的进程继续运行。

### 单步执行

`step` 运行到下一个 syscall，`step reasoning` 运行到下一个推理步骤：

```
gdb> step reasoning
[gdb] stepping reasoning

[gdb] step reasoning (step #5)
```

### 状态检视

`info` 显示 PID、状态、意图、Skill 和 token。`inspect context` 显示上下文的组成：

```
gdb> inspect context
[gdb] Context for PID 1 (CtxID: 1):
  System Prompt: 4357 chars (~1245 tokens)
  Messages: 8 total
    system:    0  (~0 tokens)
    user:      3  (~310 tokens)
    assistant: 3  (~670 tokens)
    tool:      2  (~1452 tokens)
  Total estimated tokens: ~3677
  Last Message: [tool] package main ...
```

打开的文件描述符和允许的设备可在仪表盘的 [详情面板](/zh/guide/dashboard#进程详情面板) 查看。

### 热修改

无需重启即可修改进程，从下一个推理步骤起生效：

| 命令 | 效果 |
|------|------|
| `set model <name>` | 改用同一提供商的另一个模型 |
| `set context append <text>` | 向对话追加一条用户消息 |
| `set skills add <name>` | 把某个 Skill 的说明加入对话 |
| `set env KEY=VALUE` | 在系统提示词的环境一节加入变量 |

`record start` 和 `record stop` 可在 gdb 中控制 [录制](/zh/guide/time-travel)。

---

## 脚本运行器可观测性

`rnix run` 执行 [AgentShell](/zh/guide/agentshell) 脚本时，Rnix 会为每条语句向 `events.jsonl` 写入事件，因此可以逐行跟踪脚本。

### 事件文件

脚本事件以 NDJSON（按行分隔的 JSON）格式写入：

```
~/.local/share/rnix/projects/<project-id>/steps/<process-uuid>/events.jsonl
```

在项目之外运行的脚本使用 `global/`，而不是 `projects/<project-id>/`。

每行是一个完整的 JSON 对象，事件发生时立即写入。

### 事件类型

| 事件 | 触发时机 | 用途 |
|------|---------|------|
| `ScriptStmtBegin` | 每个语句入口处 | 标记语句开始（while、spawn、if、pipeline、export 等） |
| `ScriptStmtEnd` | 每个语句退出处 | 标记完成状态（成功/错误/停止） |
| `ScriptSpawn` | `spawn` 执行前 | 捕获智能体生成意图 |
| `ScriptWhileIter` | 每次 while 循环迭代 | 追踪迭代次数（从 1 开始） |
| `ScriptCondition` | `if`/`while` 条件求值后 | 记录条件、左侧的值和结果（true/false） |
| `ScriptStmtPaused` | 已暂停的脚本停在某条语句之前 | 标记脚本等待的位置 |
| `ScriptStmtResumed` | 脚本继续运行时 | 标记暂停结束 |

### 事件结构

```json
{
  "ts_ms": 1050.5,
  "pid": 12345,
  "syscall": "ScriptWhileIter",
  "args": {
    "line": 12,
    "iteration": 1,
    "condition": "$N != 5"
  },
  "dur_ms": 0
}
```

| 字段 | 描述 |
|------|------|
| `ts_ms` | 从进程启动算起的毫秒数 |
| `pid` | 进程 ID |
| `syscall` | 事件类型（上述 Script* 类型之一） |
| `args` | 事件特定的元数据 — 始终包含 `line`（基于 1 的源代码行号） |
| `dur_ms` | 脚本事件始终为 `0` |

### 仪表盘集成

仪表盘的 Timeline 面板实时渲染带格式化摘要的脚本事件：

```
L12 ▸ while                          (语句开始)
L12 ↻ while iter=1 ($N != 5)        (循环迭代)
L12 ? $N != 5 → T                   (条件求值为 true)
L47 ↳ spawn "build hello" → $r      (智能体生成)
L47 ✓ spawn                         (语句完成)
```

三个或更多连续的同类语句事件会折叠成一组，保持时间线的可读性。

### 查看事件

可通过以下方式消费事件：

1. **仪表盘** — 时间线面板，运行中或结束后都可查看
2. **strace** — `rnix strace <pid>`
3. **IPC** — `list_events` 方法返回指定进程的事件（按 PID 或 UUID）
4. **直接文件访问** — 读取 `events.jsonl`。已结束进程的文件可能已压缩为 `events.jsonl.zst`

---

## 相关文档

- [时间旅行调试](/zh/guide/time-travel) — 录制、回放与分叉继续
- [分布式追踪](/zh/guide/distributed-tracing) — 跨进程因果追踪
- [可视化仪表盘](/zh/guide/dashboard) — 多面板 TUI 调试
- [回归测试](/zh/guide/testing) — 自动化行为测试
- [参考手册](/zh/reference/) — 完整的 syscall 和 CLI 命令详情
