## 1. Syscall 参考

### 1.1 概述

内核接口按功能分为以下几类：

| 功能分类 | 调用 | 职责 |
|---------|-------------|------|
| 进程管理 | `Spawn`、`Kill`、`Wait`、`ListProcs`、`GetPID` | 进程创建、终止、等待、查询 |
| 上下文管理 | `CtxAlloc`、`CtxRead`、`CtxWrite`、`CtxFree`、`Compact` | 上下文空间分配、读写、释放、压缩 |
| 文件系统 | `Open`、`Read`、`Write`、`Close`、`Stat` | VFS 设备的打开、读写、关闭、元数据查询 |
| 调试 | `SyscallEvent` 记录 | 调用的自动记录与追踪 |
| IPC | `Send`、`Recv`、`Pipe` | 进程间消息传递与管道 |
| 信号 | `Signal`、`SignalTree`、`SigBlock`、`SigUnblock`、`SuspendSubtree`、`ResumeSubtree` | 信号投递与阻塞、暂停进程树 |
| 挂载 | `Mount`、`Unmount`、`ListMounts` | MCP 服务器挂载 |
| 并发 | `SpawnThread`、`JoinThread`、`SpawnCoroutine`、`Yield`、`ResumeCoroutine` | 进程内的线程与协程 |
| 监督 | `SpawnSupervisor` | 监督者树 |

这些是 daemon 内部的 Go 接口。其中 `Send`、`Recv`、`Pipe`、`SigBlock`、`SigUnblock` 和并发类调用没有对应的工具、命令或 IPC 方法，只有内核内部的 Go 代码能用。其余的，智能体通过工具使用，CLI 命令和外部程序通过 [IPC](/zh/reference/ipc) 使用。

内核调用出错时返回结构化的 `*SyscallError`，包含 syscall 名称、PID、设备路径、底层错误和错误码。上下文和文件系统调用分别返回 `ContextError` 和 `VFSError`，错误码相同。见[错误处理](/zh/reference/errors)。

调用会记录为 `SyscallEvent`（见 [1.5 调试](#_1-5-调试-debugger)）。

### 1.2 进程管理（ProcessManager）

#### Spawn

创建并启动一个智能体进程，自动进入推理循环。

```
签名: Spawn(intent string, agent *agents.AgentInfo, opts SpawnOpts) (PID, error)
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `intent` | `string` | 用户意图字符串 |
| `agent` | `*agents.AgentInfo` | Agent 定义（可选，`nil` 表示通用模式） |
| `opts` | `SpawnOpts` | 配置选项（见下表） |

**SpawnOpts 字段：**

此处非完整列表；完整定义见 `kernel/kernel.go`（`SpawnOpts`）。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `Model` | `string` | `""` | LLM 模型名称（优先级：CLI > Agent manifest > 驱动默认） |
| `Provider` | `string` | `""` | LLM provider 覆盖（CLI `--provider`）；`""` = Agent manifest > 项目 `default_provider` > 全局 `default_provider` > `claude` |
| `ReasoningEffort` | `string` | `""` | 单次 spawn 的 reasoning effort 覆盖；原样透传；`""` = 依次取 Agent manifest、提供商的 `reasoning_effort` |
| `FallbackModel` | `string` | `""` | CLI `--fallback-model` 覆盖；`""` = Agent manifest fallback |
| `FallbackProvider` | `string` | `""` | CLI `--fallback-provider` 覆盖；`""` = 同 provider fallback |
| `SystemPrompt` | `string` | `""` | 系统提示词（非空时放在 Agent instructions 之前） |
| `MaxTurns` | `int` | `0` | 最大推理步数（`0` = 取 Agent manifest 的 `max_steps`，都未设置则不限制） |
| `MaxTokens` | `int64` | `0` | 单进程 token 预算（`0` = 不限制；`>0` = 耗尽时**挂起（suspend）**） |
| `MaxCost` | `float64` | `0` | 单进程花费预算，单位美元（`0` = 不限制；`>0` = 耗尽时**挂起（suspend）**） |
| `ContextBudget` | `int` | `0` | 单步 prompt token 上限（`0` = 取 Agent manifest，否则由模型的 `context_window` 推导）。超过时先压缩一次上下文，仍放不下就以 `context_full` 挂起。CLI provider 不检查此项 |
| `CtxSize` | `int` | `0` | 可选的上下文消息条数上限（`0` = 取 Agent manifest 的 `ctx_size`，都未设置则不设上限） |
| `Depth` | `int` | `0` | spawn 递归护栏的进程树深度（`0` = 顶层，超过 4 会被拒绝） |
| `AllowedTools` | `[]string` | `nil` | 工具名白名单；`nil` = 无约束 |
| `Tools` | `[]string` | `nil` | CLI `--tools`：缩小智能体可用的工具范围；出现未知工具名时 spawn 失败 |
| `StepTimeout` | `time.Duration` | `0` | 单个推理步骤的时限（`0` = 取 Agent manifest 的 `step_timeout`，都未设置则为 5 分钟） |
| `CompactThreshold` | `float64` | `0` | 触发压缩的 token 使用率（`0` = 80） |
| `GracePeriod` | `time.Duration` | `0` | 收到 `SIGTERM` 后留给进程收尾的时间（`0` = 10 秒） |
| `StartStep` | `int` | `0` | Resume：从该步开始推理循环（`0` = 从 1 正常开始） |
| `TimeoutMs` | `int64` | `0` | 超时毫秒数 |
| `ParentPID` | `PID` | `0` | 父进程 PID（`0` = 顶层 CLI 级 spawn） |

**返回值：** `(PID, error)`

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | 父进程不存在（`ParentPID > 0` 但查找失败） |
| `INVALID` | 父进程已经结束 |
| `INTERNAL` | 上下文分配失败或系统提示词设置失败 |
| `DRIVER` | 无法解析提供商，或打不开对应的 LLM 设备 |

**行为：**

1. 检查深度上限和工具限制
2. 创建 `Process`，分配新的 PID 和 UUID，并登记到父进程
3. 计算设备与工具限制：Agent 自身的限制与父进程的限制取交集
4. 由 Agent instructions、Skill、项目 `AGENTS.md` 和记忆组装系统提示词
5. `CtxAlloc` → 分配上下文（默认不限消息条数），把意图作为第一条用户消息写入
6. 打开 `/dev/llm/<provider>`，保留该 FD 供 LLM 调用使用
7. 启动 goroutine：`Created → Running`，运行 `reasonStep` 循环
8. 触发 `OnSpawn` 回调，带上解析后的 provider 和 model

**示例：**

```go
pid, err := kern.Spawn("分析代码", agentInfo, kernel.SpawnOpts{
    Model:    "sonnet",
    MaxTurns: 5,
})
```

---

#### Kill

向目标进程发送信号。

```
签名: Kill(pid PID, signal Signal) error
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `pid` | `PID` | 目标进程 ID |
| `signal` | `Signal` | `SIGTERM(1)`、`SIGKILL(2)`、`SIGINT(3)`、`SIGPAUSE(4)` 或 `SIGRESUME(5)` |

**返回值：** `error`

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | 进程不存在 |
| `INVALID` | 信号值不在合法范围 `SIGTERM(1)`..`SIGRESUME(5)` 内 |
| `INTERNAL` | 信号无法投递 |

**幂等性：** Kill 已处于 Zombie 或 Dead 状态的进程为 no-op，不返回错误。

**行为：**

- `SIGTERM`：取消当前 LLM 调用，并留出收尾时间（默认 10 秒）。
- `SIGKILL` / `SIGINT`：立即取消进程。
- `SIGPAUSE` / `SIGRESUME`：挂起或恢复该进程及其后代。
- 对 **Suspended** 进程发送终止信号会直接结束它。用 `Kill` 向已挂起的进程发送 `SIGPAUSE` 或 `SIGRESUME` 没有效果；恢复请用 `Signal` 或 `rnix resume`。

**示例：**

```go
err := kern.Kill(1, types.SIGTERM)
```

---

#### Wait

阻塞等待目标进程结束，然后执行完整的资源释放序列。

```
签名: Wait(pid PID) (ExitStatus, error)
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `pid` | `PID` | 目标进程 ID |

**返回值：** `(ExitStatus, error)`

`ExitStatus` 结构：

| 字段 | 类型 | 说明 |
|------|------|------|
| `Code` | `int` | 退出码（`0` = 正常，非零 = 异常） |
| `Reason` | `string` | 人类可读的退出原因 |
| `Result` | `string` | 进程的最终输出 |
| `Err` | `error` | 底层错误（正常退出时为 `nil`） |

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | 进程不存在 |

**行为：** 阻塞直到进程结束，然后触发 `reapProcess`（见[资源释放顺序](/zh/reference/process-model)）。进程被挂起后又恢复时，`Wait` 会继续等待恢复后的进程。即使 `Wait` 和后台 reaper 并发调用，`reapProcess` 也只执行一次。

**示例：**

```go
exit, err := kern.Wait(1)
fmt.Printf("exit code: %d, reason: %s\n", exit.Code, exit.Reason)
```

---

#### ListProcs

返回所有进程的快照列表。

```
签名: ListProcs() []ProcInfo
```

**参数：** 无

**返回值：** `[]ProcInfo`

**ProcInfo 结构（主要字段）：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `PID` | `PID` | 进程 ID |
| `UUID` | `string` | 稳定的进程标识；恢复和 daemon 重启后保持不变 |
| `PPID` | `PID` | 父进程 ID |
| `State` | `ProcessState` | 进程状态 |
| `Intent` | `string` | 用户意图 |
| `Skills` | `[]string` | Skill 名称列表 |
| `TokensUsed` | `int` | 累计 token 消耗 |
| `CreatedAt` | `time.Time` | 创建时间 |
| `CtxID` | `CtxID` | 上下文 ID |
| `Result` | `string` | 最终输出结果 |
| `AllowedDevices` | `[]string` | 设备权限白名单 |
| `Provider` | `string` | 解析后的 LLM 提供商名称 |
| `Model` | `string` | 解析后的模型名称 |
| `SuspendReason` | `string` | 进程挂起的原因 |
| `ExitCode` / `ExitReason` | `int` / `string` | 已结束进程的退出状态 |

**行为：** 遍历进程表，对每个进程加锁读取快照。返回值是值拷贝，不包含对进程对象的引用。

**示例：**

```go
procs := kern.ListProcs()
for _, p := range procs {
    fmt.Printf("PID %d: %s (%s)\n", p.PID, p.Intent, p.State)
}
```

---

#### GetPID

获取当前进程 PID，类似 Unix 的 `getpid(2)` 系统调用。

```
签名: Process.GetPID() PID
```

**返回值：** 调用者自身的进程 PID（`types.PID`）。

**行为：** 作为 `Process` 的方法实现（而非 `ProcessManager` 接口方法），因为 PID 是进程自身的不可变属性。PID 在创建后不会改变，因此无需加锁。

---

### 1.3 上下文管理（ContextManager）

#### CtxAlloc

分配一个新的上下文空间。

```
签名: CtxAlloc(size int) (CtxID, error)
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `size` | `int` | 最大消息数量；`<= 0` = 不设上限 |

**返回值：** `(CtxID, error)`

**默认值：** `0`（不设上限）。上下文压力按 token 计算，而不是按消息条数；只有需要硬性限制消息条数时才设置正数 `size`（来自 `ctx_size`）。

**行为：** 分配全局递增的 `CtxID`，创建空的 `Context` 对象（`Messages` 为空切片，`MaxSize` 为指定值）。

**示例：**

```go
cid, err := ctxMgr.CtxAlloc(0)
```

---

#### CtxRead

读取上下文内容。

```
签名: CtxRead(cid CtxID, offset int, length int) ([]byte, error)
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `cid` | `CtxID` | 上下文 ID |
| `offset` | `int` | 消息起始索引（0-based） |
| `length` | `int` | 读取消息数量 |

**特殊用法：** `offset=0, length=0` 读取全部内容。

**返回值：** `([]byte, error)` — JSON 序列化的上下文

**返回格式：**

```json
{
  "system_prompt": "...",
  "messages": [
    {"role": "user", "content": "..."},
    {"role": "assistant", "content": "..."}
  ]
}
```

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | 上下文不存在 |
| `INTERNAL` | JSON 序列化失败 |

**示例：**

```go
data, err := ctxMgr.CtxRead(cid, 0, 0) // 读取全部
```

---

#### CtxWrite

向上下文写入消息。

```
签名: CtxWrite(cid CtxID, offset int, data []byte) error
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `cid` | `CtxID` | 上下文 ID |
| `offset` | `int` | `0` = 追加新消息；`1..N` = 覆写第 `offset` 个消息（1-based 索引，对应 `Messages[offset-1]`） |
| `data` | `[]byte` | JSON 序列化的 `Message` |

**Message 格式：**

```json
{"role": "system|user|assistant|tool", "content": "...", "tool_call_id": "..."}
```

**Role 枚举：** `system`、`user`、`assistant`、`tool`

**返回值：** `error`

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | 上下文不存在 |
| `INTERNAL` | JSON 解析失败、达到消息条数上限（`offset=0` 且设置了上限时）、offset 越界（`offset < 0` 或 `offset > len(Messages)`） |

**示例：**

```go
msg := `{"role": "user", "content": "分析代码"}`
err := ctxMgr.CtxWrite(cid, 0, []byte(msg)) // 追加消息
```

---

#### CtxFree

释放上下文空间。

```
签名: CtxFree(cid CtxID) error
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `cid` | `CtxID` | 上下文 ID |

**返回值：** `error`

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | 上下文不存在 |

**示例：**

```go
err := ctxMgr.CtxFree(cid)
```

---

#### CtxCompact

通过摘要历史消息来压缩上下文，释放 token 容量。

```
签名: Compact(cid CtxID, opts CompactOpts) (*CompactResult, error)
```

要从外部压缩一个运行中的进程，使用 IPC 的 `compact` 方法：

```json
{"method": "compact", "payload": {"pid": 7, "custom_instructions": "保留所有文件路径"}}
```

**请求：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `pid` | `PID` | 目标进程 ID，进程必须处于运行状态 |
| `custom_instructions` | `string` | 可选，给摘要 LLM 的附加指令 |

**响应：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `pre_tokens` | `int` | 压缩前的 token 数 |
| `post_tokens` | `int` | 压缩后的 token 数 |
| `restored` | `[]string` | 恢复的条目类型：`file`、`skill`、`plan` |

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | 进程不存在 |
| `INTERNAL` | 进程未在运行、已有压缩在进行、LLM 摘要失败，或上下文少于 2 条消息 |

**触发方式：**

自动压缩由 token 用量触发。CLI provider 自己管理上下文，不做自动压缩：

| 触发类型 | 条件 | 配置字段 |
|---------|-----------|-------------|
| `token_threshold` | Token 使用率超过阈值（刻度 = 模型 `context_window` × 0.9，未配置时为 200k） | `CompactThreshold`（默认：`80.0`%） |
| `precompact` | 即将到来的工具结果放不下；仅在显式设置了 `ctx_size` 上限时可达 | 自动 |
| `context_full` | 单步输入超过 `context_budget` | `ContextBudget` |
| `context_length` | 提供商因请求过长而拒绝 | 自动 |
| `context_full_resume` | 恢复因 `context_full` 挂起的进程 | 自动 |
| `manual` | 通过 IPC `compact` 方法 | — |

**落点与闸门（自动压缩）：**

- **落在阈值之下**：不调用 LLM、只清除旧工具输出时（提前回收，或压缩失败后的兜底），目标为 `阈值 / 1.5`（默认 80% 时为 53.3%）。释放不了这么多就什么都不改，避免为很小的收益让 prompt 缓存失效。
- **前置检查**（仅 `token_threshold`）：调用 LLM 之前，若可回收的历史（扣除压缩后会恢复的部分）不到历史的 5%，直接跳过。
- **请求瘦身**：摘要请求中每条工具输出截断到 600 token，真实上下文不受影响。
- **失败闩锁**：自动压缩失败一次后，该进程暂停自动压缩（IPC 进程信息中的 `compact_latched`，同时发出 `CompactLatch` 事件）。手动压缩成功会重新启用，resume 也会清除。失败事件带 `failure_kind`：`timeout`、`cancelled` 或 `other`。因进程被暂停或终止而取消的压缩，不会让自动压缩停用。

**行为：**

1. 获取压缩锁 — 每个进程同一时间只能执行一次压缩
2. 取得所有消息的快照
3. 使用结构化的 9 段摘要提示词调用 LLM
4. 检查摘要；被截断、拒答或为空的摘要视为失败，历史保持不变
5. 用 `[compact_boundary]` 标记消息和摘要替换历史
6. 恢复压缩后上下文：最近读取的文件（最多 5 个，每个 5K tokens，总计 50K）、活跃 Skill（每个 5K，总计 25K）和当前计划

**配置：**

| 字段 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `CompactThreshold` | `float64` | `80.0` | 触发自动压缩的 token 使用率阈值 |
| `CompactTimeout` | `duration` | 派生 | 压缩 LLM 调用的超时。优先级：spawn 选项 > `agent.yaml` 的 `compact_timeout` > 提供商 `timeout_sec` × 4（驱动默认 5 分钟 → 20 分钟）> 地板 `30s` |

使用率（按提供商上报的 prompt tokens）超过 70% 时，会在 system prompt 中加入节省上下文的提示。该值固定。

**特性标志：** 可用 [Feature Profile](/zh/guide/configuration) 的 `compaction` 标志关闭自动压缩。除 `baseline` 外，各 profile 默认都启用。

---

### 1.4 文件系统（FileSystem）

#### Open

打开 VFS 设备路径，返回文件描述符。

```
签名: Open(pid PID, path string, flags OpenFlag) (FD, error)
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `pid` | `PID` | 进程 ID |
| `path` | `string` | VFS 路径（如 `/dev/llm/claude`） |
| `flags` | `OpenFlag` | `O_RDONLY(0)`、`O_WRONLY(1)`、`O_RDWR(2)` |

**返回值：** `(FD, error)` — FD 从 3 开始递增

**路径匹配规则：**

1. **精确匹配** — 路径完全一致（如 `/dev/shell`）
2. **最长前缀匹配** — 选择最长前缀，剩余部分作为 subpath 传给设备工厂
   - 例：`/dev/fs/path/to/file` → 匹配 `/dev/fs`，subpath = `/path/to/file`

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | 设备不存在 |
| `DRIVER` | 驱动打开该路径失败。驱动也可能返回更具体的错误码，如 `PERMISSION`、`NOT_FOUND` |

**示例：**

```go
fd, err := v.Open(pid, "/dev/llm/claude", vfs.O_RDWR)
```

---

#### Read

从文件描述符读取数据。

```
签名: Read(pid PID, fd FD, length int) ([]byte, error)
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `pid` | `PID` | 进程 ID |
| `fd` | `FD` | 文件描述符 |
| `length` | `int` | 最大读取字节数 |

**返回值：** `([]byte, error)`

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | FD 无效（进程无 FDTable 或 FD 不存在） |
| `DRIVER` | 驱动读取失败；驱动也可能返回更具体的错误码 |

**示例：**

```go
data, err := v.Read(pid, fd, 65536)
```

---

#### Write

向文件描述符写入数据。

```
签名: Write(ctx context.Context, pid PID, fd FD, data []byte) error
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `ctx` | `context.Context` | 支持取消（Kill 信号中断 LLM 调用） |
| `pid` | `PID` | 进程 ID |
| `fd` | `FD` | 文件描述符 |
| `data` | `[]byte` | 写入数据 |

**返回值：** `error`

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | FD 无效 |
| `DRIVER` | 驱动写入失败；驱动也可能返回更具体的错误码，如 `TIMEOUT`、`RATE_LIMIT` |

> `Write` 接受 `context.Context` 参数以支持 Kill 时中断正在进行的 LLM 调用。这是 VFS 中唯一需要 `ctx` 参数的操作。

**示例：**

```go
err := v.Write(ctx, pid, fd, []byte(`{"intent":"分析代码"}`))
```

---

#### Close

关闭文件描述符。

```
签名: Close(pid PID, fd FD) error
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `pid` | `PID` | 进程 ID |
| `fd` | `FD` | 文件描述符 |

**返回值：** `error`

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | FD 无效 |
| `DRIVER` | 驱动关闭失败 |

**行为：** 调用设备的 `Close()` 方法并从 FDTable 中原子移除 FD。

**示例：**

```go
err := v.Close(pid, fd)
```

---

#### Stat

查询路径元数据。

```
签名: Stat(path string) (FileStat, error)
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `path` | `string` | VFS 路径 |

**返回值：** `(FileStat, error)`

**FileStat 结构：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `Name` | `string` | 路径名称 |
| `Size` | `int64` | 文件大小 |
| `IsDevice` | `bool` | 是否为设备 |
| `DevicePath` | `string` | 匹配的设备注册路径 |

**错误码：**

| 错误码 | 触发条件 |
|--------|---------|
| `NOT_FOUND` | 设备不存在 |
| `DRIVER` | 元数据获取失败 |

**示例：**

```go
stat, err := v.Stat("/dev/llm/claude")
```

---

### 1.5 调试（Debugger）

#### SyscallEvent 自动记录

进程发起的调用会记录为 `SyscallEvent`，写入进程数据目录下的 `events.jsonl`，并通过进程的 `DebugChan`（缓冲 256）传递给实时追踪。

**事件创建：**

```go
event := debug.NewEvent(pid, createdAt, syscall, args)
```

**事件完成：**

```go
debug.CompleteEvent(&event, result, err, duration)
```

**SyscallEvent 结构：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `Timestamp` | `time.Duration` | 相对于进程创建时间的偏移量 |
| `PID` | `PID` | 进程 ID |
| `Syscall` | `string` | 与接口方法名一致（`"Spawn"`、`"Open"`、`"CtxWrite"` 等） |
| `Args` | `map[string]any` | 调用参数快照 |
| `Result` | `any` | 返回值 |
| `Err` | `error` | 错误信息 |
| `Duration` | `time.Duration` | 执行耗时 |
| `TraceID` / `SpanID` | `string` | 分布式追踪标识 |

**传递机制：**

- 通过 `debug.EmitEvent(ch, event)` 非阻塞写入 `DebugChan`
- 缓冲满时丢弃最旧的事件，调用本身不会阻塞
- `DebugChan` 为 `nil` 时跳过（零开销）
- 关闭前先将 `proc.DebugChan` 置 `nil`（持锁操作），防止并发写入

**消费方式：** 通过 IPC `attach_debug` 方法流式获取（见 [IPC 架构](/zh/reference/ipc)），`rnix strace` 就使用这个方法。

---

### 1.6 IPC 管理（IPCManager）

#### Send

向目标进程发送消息。

```
签名: Send(senderPID PID, targetPID PID, data []byte) error
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `senderPID` | `PID` | 发送者进程 ID |
| `targetPID` | `PID` | 目标进程 ID |
| `data` | `[]byte` | 消息数据 |

**错误码：** `NOT_FOUND`（发送者或目标不存在，或目标已经结束）

#### Recv

阻塞接收消息。

```
签名: Recv(pid PID) (*Message, error)
```

阻塞直到消息到达。等待期间队列关闭或进程被取消时，返回 `TIMEOUT`。

#### Pipe

创建进程间管道。

```
签名: Pipe(writerPID PID, readerPID PID) (writeFD FD, readFD FD, error)
```

返回两个文件描述符：writer 端和 reader 端。管道缓冲上限 64 KiB。writer 关闭后，reader 读完剩余数据再收到文件结束；reader 关闭后继续写入会返回 `BROKEN_PIPE`。

### 1.7 信号管理（SignalManager）

#### Signal

投递信号到目标进程。

```
签名: Signal(pid PID, sig Signal) error
```

5 种信号：

| 信号 | 值 | 可阻塞 | 可自定义 Handler | 默认行为 |
|------|-----|--------|-----------------|---------|
| `SIGTERM` | `1` | ✓ | ✓ | 结束进程，留有收尾时间 |
| `SIGKILL` | `2` | ✗ | ✗ | 立即结束进程 |
| `SIGINT` | `3` | ✓ | ✓ | 立即结束进程 |
| `SIGPAUSE` | `4` | ✓ | ✓ | 挂起进程及其后代 |
| `SIGRESUME` | `5` | ✓ | ✓ | 恢复进程及其已挂起的后代 |

与 `Kill` 不同，对已经结束的进程调用 `Signal` 会返回 `NOT_FOUND`。

#### SignalTree

```
签名: SignalTree(pid PID, sig Signal) (int, error)
```

向进程及其所有后代投递信号，返回涉及的进程数。

#### SigBlock / SigUnblock

```
签名: SigBlock(pid PID, sig Signal) error
签名: SigUnblock(pid PID, sig Signal) error
```

被阻塞的信号会保留为 pending，解除阻塞时投递。阻塞 `SIGKILL` 返回 `INVALID`。

#### SuspendSubtree / ResumeSubtree

```
签名: SuspendSubtree(root PID) (int, error)
签名: ResumeSubtree(root PID) (affected int, skipped int, err error)
```

挂起或恢复一个进程及其后代，不影响 `root` 的父进程。见[进程恢复](/zh/guide/process-resume)。

### 1.8 挂载管理（MountManager）

```
签名: Mount(path string, config MCPConfig) error
签名: Unmount(path string) error
签名: ListMounts() []MCPMount
```

MCP 服务器挂载到 `/mnt/mcp/{pid}-{serverName}` 路径；其他路径返回 `INVALID`，服务器启动失败返回 `DRIVER`。进程结束时释放它的挂载，daemon 停止时释放其余全部挂载。

### 1.9 三级并发模型

进程可以运行线程和协程。父进程必须处于运行状态，否则这些调用返回 `INVALID`。

#### SpawnThread

```
签名: SpawnThread(parentPID PID, intent string) (TID, error)
签名: JoinThread(parentPID PID, tid TID) error
```

线程共享父进程的上下文，在独立的 goroutine 中运行。父进程被取消时线程也被取消。

#### SpawnCoroutine

```
签名: SpawnCoroutine(parentPID PID, fn CoroutineFunc) (CoID, error)
签名: Yield(parentPID PID, coID CoID, value any) error
签名: ResumeCoroutine(parentPID PID, coID CoID) (any, error)
```

`CoroutineFunc` 为 `func(yield func(any)) any`。协程采用协作式调度：每次 `ResumeCoroutine` 让函数运行到下一个 `yield`，并返回 yield 出的值。

### 1.10 Supervisor 管理

```
签名: SpawnSupervisor(spec SupervisorSpec) (PID, error)
```

创建一个 supervisor 并启动它的子进程。策略：`one_for_one`（默认）、`one_for_all`、`rest_for_one`。默认允许 60 秒内重启 3 次。没有子进程或策略未知时返回 `INVALID`。见[监控与 Supervisor](/zh/guide/monitoring)。

---

