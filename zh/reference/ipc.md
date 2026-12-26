## 5. IPC 架构

### 5.1 Daemon 生命周期

Rnix 采用 daemon 架构：一个后台 daemon 持有唯一的内核实例和进程表，所有 CLI 命令作为客户端通过 Unix domain socket 通信。

**自动启动（`EnsureDaemon`）：**

1. CLI 命令调用 `EnsureDaemon()`
2. 尝试连接现有 daemon 并发送 `ping`
3. 失败时启动新 daemon 进程（`rnix daemon --internal`，`setsid` 独立会话）
4. 轮询等待就绪（每 100ms 重试，持续 3 秒；新进程仍在启动时最多等待 60 秒）
5. 返回已连接的 `*Client`

**自动停止（空闲超时）：**

- 默认超时：60 秒（`DefaultIdleTimeout`）
- 停止条件：没有 created、running 或 suspended 进程，没有活跃连接，也没有已安排的 cron 任务
- 检查周期：每 5 秒（`idleCheckEvery`）
- 任一条件不满足时，重新计时

**手动停止：**

```bash
rnix daemon stop
```

**启动文件：**

- 崩溃的 daemon 遗留的 socket 文件由下一个 daemon 在启动时删除
- daemon 将 PID 写入 `rnix.pid`，将错误输出写入 `daemon-stderr.log`，两者都与 socket 在同一目录（诊断用途）

### 5.2 Socket 路径规则

Socket 路径按以下优先级确定：

1. **`$XDG_RUNTIME_DIR/rnix/rnix.sock`** — 如 `/run/user/1000/rnix/rnix.sock`
2. **`/tmp/rnix-{uid}/rnix.sock`** — 降级方案，位于系统临时目录（`$XDG_RUNTIME_DIR` 未设置时）

目录权限：`0700`（仅当前用户可访问）。该目录必须属于当前用户。

测试可通过 `SocketPathOverride` 变量注入自定义路径。

### 5.3 NDJSON 协议

IPC 通信使用 NDJSON（Newline Delimited JSON）格式，每行一个 JSON 对象。

**Request 格式：**

```json
{"method": "list_steps", "payload": {"pid": 1}}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `method` | `string` | 请求方法（见 [5.4 Method 枚举](#_5-4-method-枚举)） |
| `payload` | `object` | 方法特定的请求参数（可选） |

**Response 格式：**

```json
{"ok": true, "payload": {...}}
{"ok": false, "error": {"code": "...", "message": "..."}}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `ok` | `bool` | 是否成功 |
| `payload` | `object` | 方法特定的响应数据（成功时） |
| `error` | `object` | 结构化错误信息（失败时） |

单行请求最大 1 MiB。请求格式错误、方法未知或单行过长时返回 `INVALID` 错误，并关闭连接。

### 5.4 Method 枚举

| Method | 类型 | Payload 类型 | 说明 |
|--------|------|-------------|------|
| `ping` | 请求-响应 | — | 活性检查，返回版本号 |
| `daemon_status` | 请求-响应 | — | daemon 的版本、PID、启动时间和功能配置 |
| `spawn` | 流式 | `SpawnRequest` | 创建进程，流式返回进度事件 |
| `spawn_pipeline` | 流式 | `SpawnPipelineRequest` | 以管道方式运行多个智能体 |
| `exec_script` | 流式 | `ExecScriptRequest` | 运行 AgentShell 脚本 |
| `list_procs` | 请求-响应 | — | 获取进程表中的进程列表 |
| `list_all_procs` | 请求-响应 | `ListAllProcsRequest` | 获取所有进程列表（含历史记录）；可选 `offset` 和 `limit` |
| `wait` | 请求-响应 | `WaitRequest` | 等待进程结束，返回退出码 |
| `kill` | 请求-响应 | `KillRequest` | 发送信号到进程 |
| `signal_tree` | 请求-响应 | `SignalTreeRequest` | 向进程及其所有后代发送信号 |
| `pause_subtree` | 请求-响应 | `PauseSubtreeRequest` | 挂起进程及其运行中的后代 |
| `resume_subtree` | 请求-响应 | `ResumeSubtreeRequest` | 继续进程及其已挂起的后代 |
| `suspend` | 请求-响应 | `SuspendRequest` | 挂起单个运行中的进程 |
| `resume` | 请求-响应 | `ResumeRequest` | 恢复已挂起或已结束的进程，或从中分叉 |
| `list_resumable` | 请求-响应 | — | 列出可从落盘历史恢复的进程 |
| `compact` | 请求-响应 | `CompactRequest` | 手动压缩进程上下文 |
| `answer_user` | 请求-响应 | `AnswerUserRequest` | 向待处理的 `ask_user` 提问投递用户答复 |
| `list_events` | 请求-响应 | `ListEventsRequest` | 列出进程事件（已结束进程从磁盘加载） |
| `attach_debug` | 流式 | `AttachDebugRequest` | 订阅 SyscallEvent 流 |
| `attach_log` | 流式 | `AttachLogRequest` | 订阅进程的推理日志 |
| `get_step_detail` | 请求-响应 | `GetStepDetailRequest` | 检索单个步骤记录 |
| `list_steps` | 请求-响应 | `ListStepsRequest` | 列出进程的所有步骤摘要 |
| `get_raw_capture` | 请求-响应 | `GetRawCaptureRequest` | 检索原始 LLM 请求/响应记录；`stream` 为 true 时流式返回 |
| `get_proc_detail` | 请求-响应 | `GetProcDetailRequest` | 获取进程详细信息 |
| `shutdown` | 请求-响应 | — | 优雅关闭 daemon |

此外还有 intent / trace / mcp / gdb / record / gc 等运维方法——完整枚举见 `ipc/protocol.go`（`Method` 常量）。

**SpawnRequest：**

```json
{"intent": "分析代码", "agent": "code-analyst", "model": "deepseek-flash", "max_steps": 10}
```

**KillRequest：**

```json
{"pid": 1, "signal": 1}
```

`signal` 省略时默认为 SIGTERM(1)。可以用 `uuid` 代替 `pid`。

**SignalTreeRequest：**

```json
{"pid": 1, "signal": 4}
```

`signal` 省略时默认为 SIGPAUSE(4)。若提供 `uuid` 字段则从 UUID 解析 PID。响应：`{"affected": 3}` — 收到信号的进程数。

**ResumeRequest：**

```json
{"uuid": "01912345-6789-7abc-..."}
```

可选字段：`fork`（以新 UUID 作为新进程继续）、`from_step`（回到较早的步骤）、`new_input`（补充说明）。响应：`{"pid": 5, "uuid": "...", "resumed_from_step": 3}`，有需要用户了解的情况时附带 `warning`。

**AttachDebugRequest：**

```json
{"pid": 1}
```

可以用 `uuid` 代替 `pid`。

**PingResponse：**

```json
{"version": "0.20.0"}
```

`version` 字段反映运行中 daemon 的构建版本号（此处取值仅作示意）。

### 5.5 StreamEvent 流式协议

流式方法（如 `spawn`、`attach_debug`）使用 `StreamEvent` 逐行推送事件：

```json
{"type": "progress", "payload": {...}}
```

**StreamEventType 枚举：**

| 类型 | 说明 | 使用场景 |
|------|------|---------|
| `progress` | 进程的进度 | spawn 流 |
| `complete` | 进程完成或自行挂起 | spawn 流 |
| `error` | 请求失败；payload 为 `{"code", "message"}` | 所有流 |
| `ask_user` | 智能体提问；用 `answer_user` 回答 | spawn 流 |
| `syscall_event` | SyscallEvent | attach_debug 流 |
| `log_entry` | 推理日志条目 | attach_log 流 |
| `raw_capture` | 原始 LLM 请求/响应 | 带 `stream` 的 get_raw_capture |
| `eof` | 流结束标记 | attach_debug、attach_log 和 get_raw_capture 流 |

意图执行和 gdb 会话使用各自的类型，前缀为 `intent_` 和 `gdb_`。

**ProgressPayload 结构（spawn 流）：**

| 字段 | 类型 | 事件 | 说明 |
|------|------|------|------|
| `event` | `string` | 所有 | `"spawn"`、`"step"`、`"step_complete"`、`"thinking"`、`"stem_diff"`、`"complete"`、`"error"` |
| `pid` | `PID` | 所有 | 进程 ID |
| `intent` | `string` | spawn | 用户意图 |
| `provider` | `string` | spawn | 解析后的 LLM 提供商名称 |
| `model` | `string` | spawn | 解析后的模型名称 |
| `uuid` | `string` | spawn | 进程 UUID |
| `step` | `int` | step、step_complete、thinking | 当前步数 |
| `total` | `int` | step | 最大步数（没有限制时省略） |
| `action` | `string` | step_complete | 步骤的动作类型 |
| `summary` | `string` | step_complete | 步骤的简短摘要 |
| `has_error` | `bool` | step_complete | 步骤是否失败 |
| `duration_ms` | `float64` | step_complete | 步骤耗时（毫秒） |
| `thinking_text` | `string` | thinking | 思考文本 |
| `result` | `string` | complete | 最终结果 |
| `exit_code` | `int` | complete | 退出码（为 0 时省略） |
| `exit_reason` | `string` | complete | 退出原因 |
| `tokens_used` | `int` | complete | token 消耗 |
| `error_message` | `string` | error | 错误信息 |

**SyscallEventWire 结构（attach_debug 流）：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `timestamp_ms` | `int64` | 相对进程创建时间（毫秒） |
| `pid` | `PID` | 进程 ID |
| `syscall` | `string` | Syscall 名称 |
| `args` | `map[string]any` | 调用参数 |
| `result` | `any` | 返回值 |
| `error` | `string` | 错误信息 |
| `duration_ms` | `float64` | 执行耗时（毫秒） |
| `trace_id` / `span_id` | `string` | 事件所属的 trace（没有时省略） |

### 5.6 连接复用语义

IPC Server 采用请求循环连接模型：

**大多数方法（如 `ping`、`list_procs`、`kill`）：**

- 发送 Response 后，继续在同一连接上等待下一个 Request
- 客户端可在单个连接上发送多次请求
- 用途：`EnsureDaemon()` 的 `ping` 探活与后续操作共用连接

**接管连接的方法（`spawn`、`spawn_pipeline`、`exec_script`、`attach_debug`、`attach_log`、`attach_gdb`、`apply_intent`、`resume_watch`、`wait`）：**

- handler 接管连接，直到流或等待结束
- 随后 handler 返回，连接关闭
- 同一连接不再接受新请求

**`shutdown` 方法：**

- 发送 Response 后，异步触发 `Shutdown()`，handler 返回并关闭连接

### 5.7 Spawn 流式协议示例

```
Client → Server:  {"method":"spawn","payload":{"intent":"分析代码","agent":"code-analyst"}}

Server → Client:  {"ok":true,"payload":{"pid":1,"uuid":"01912345-..."}}
Server → Client:  {"type":"progress","payload":{"event":"spawn","pid":1,"intent":"分析代码","provider":"claude",...}}
Server → Client:  {"type":"progress","payload":{"event":"step","pid":1,"step":1}}
Server → Client:  {"type":"progress","payload":{"event":"step_complete","pid":1,"step":1,"action":"tool_call",...}}
Server → Client:  {"type":"progress","payload":{"event":"step","pid":1,"step":2}}
Server → Client:  {"type":"complete","payload":{"event":"complete","pid":1,"result":"分析结果...","exit_reason":"completed","tokens_used":1234}}

（连接关闭，IPC Server 回收 Zombie 进程）
```

### 5.8 AttachDebug 流式协议示例

```
Client → Server:  {"method":"attach_debug","payload":{"pid":1}}

Server → Client:  {"ok":true}
Server → Client:  {"type":"syscall_event","payload":{"timestamp_ms":13,"pid":1,"syscall":"Open","args":{"flags":2,"path":"/dev/llm/claude"},"result":3,"duration_ms":1.0}}
Server → Client:  {"type":"syscall_event","payload":{"timestamp_ms":14,"pid":1,"syscall":"Write","args":{"fd":3,"size":1234},"duration_ms":5200.0}}
Server → Client:  {"type":"syscall_event","payload":{"timestamp_ms":5214,"pid":1,"syscall":"Read","args":{"fd":3,"length":1048576},"result":892,"duration_ms":2.0}}
...
Server → Client:  {"type":"eof"}

（进程退出 → DebugChan 关闭 → 发送 eof → 连接关闭）
```

对于已结束的进程，返回的是已记录的事件。

### 5.9 ProcInfoWire 暂停字段

`ProcInfoWire` 结构体（用于 `list_procs` 和 `list_all_procs` 中进程信息的序列化）包含暂停状态字段：

| JSON | 类型 | 说明 |
|------|------|------|
| `is_paused` | `bool` | 进程是否处于挂起状态 |
| `paused_at_ms` | `int64` | 本次挂起开始的 Unix 毫秒时间戳（未挂起时省略） |
| `paused_total_ms` | `int64` | 此前累计的挂起时间（毫秒） |

客户端（CLI、Dashboard）可据此显示暂停状态，并计算扣除挂起时间后的耗时。

### 5.10 ProcInfoWire 计量与恢复字段

以下字段为空或为零时省略：

| JSON | 类型 | 说明 |
|------|------|------|
| `cum_input_tokens` | `int` | 进程生命周期累计输入 token（落盘，resume 后恢复） |
| `cum_cached_input_tokens` | `int` | 累计缓存读取输入 token |
| `cum_cache_creation_input_tokens` | `int` | 累计缓存写入输入 token |
| `cum_output_tokens` | `int` | 累计输出 token |
| `suspend_reason` | `string` | 挂起原因，如 `user_paused`、`quota_exhausted`、`context_full` |
| `resume_at_ms` | `int64` | 额度挂起时，服务端声明的窗口重置时间，到点自动恢复（没有该字段 = 只能手动恢复） |
| `exit_reason` / `exit_code` / `exit_code_set` | `string` / `int` / `bool` | 已结束进程的结束原因与退出码；仅当 `exit_code_set` 为 true 时 `exit_code` 才有意义 |
| `result_partial` | `bool` | 结果不完整（运行被中断）；请据此判断，不要解析 `[partial]` 文本前缀 |
| `compact_latched` | `bool` | 自动压缩因失败而暂停；手动压缩成功或 resume 后清除 |
| `thinking_binding_drop` | `bool` | Claude 思考块恢复模式已开启（resume 后保留） |
| `usage_provenance` | `string` | token 用量的来源：`api_response`（API 响应）或 `cli_stream`（CLI 输出） |

---

