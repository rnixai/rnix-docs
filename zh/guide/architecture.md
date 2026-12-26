# Rnix 架构文档

本文档面向希望深入理解 Rnix 内部设计的贡献者。阅读前建议先熟悉 [核心概念](/zh/guide/concepts)，这里不再复述概念定义，而是聚焦**设计决策、接口边界、数据流和扩展路径**。

> 如需查询具体 API 签名和参数细节，请参阅 [参考手册](/zh/reference/)。
> 如需实战操作指引，请参阅 [教程](/zh/tutorials/)。

---

## 目录

1. [微内核设计](#_1-微内核设计)
2. [进程模型](#_2-进程模型)
3. [驱动层](#_3-驱动层)
4. [上下文管理](#_4-上下文管理)
5. [步骤记录系统](#_5-步骤记录系统)

---

## 1. 微内核设计

### 1.1 设计哲学

Rnix 内核采用**接口组合模式**——将系统调用按功能分类为独立的子接口，由一个统一的 `KernelImpl` 结构体组合实现。这个设计选择源于 OS 隐喻与 Go 语言特性的交汇：

- **Unix 微内核隐喻**：传统微内核将进程管理、文件系统、IPC 分离为独立的服务器。Rnix 在单进程内以接口边界模拟这种分离，每个子接口各自承担一个功能域的职责。
- **Go 接口组合的天然适配**：Go 的小接口 + 组合优于大接口的哲学恰好匹配——每个子接口只定义少量方法，职责清晰、可独立测试、可独立演进。

决策记录：接口组合模式 vs 单一大接口 vs 函数集合——选择接口组合的核心理由是**扩展性**：新增一类 syscall 只需定义新接口并在 `KernelImpl` 上实现，不影响已有子接口的编译和测试。

### 1.2 KernelImpl 与子接口

`KernelImpl` 是内核的核心实现结构体，定义于 `kernel/kernel.go`。其中的核心字段（节选）：

```go
type KernelImpl struct {
    procTable *xsync.SyncMap[types.PID, *Process]
    vfs       *vfs.VFS
    ctxMgr    *rnixctx.Manager
    callbacks KernelCallbacks

    reapCh       chan types.PID
    stopCh       chan struct{}
    reaperWg     sync.WaitGroup
    shutdownOnce sync.Once

    mountMgr MountManager
    // ...
}
```

它通过方法集合实现以下分类子接口（`MountManager` 除外，它作为字段持有）：

| 子接口 | 方法 | 职责 |
|--------|------|------|
| **ProcessManager** | `Spawn(intent, agent, opts) (PID, error)` | 进程创建（分配 PID、上下文、FD，启动推理 goroutine） |
|  | `Kill(pid, signal) error` | 向进程发送信号 |
|  | `Wait(pid) (ExitStatus, error)` | 阻塞等待进程结束并触发 reapProcess 资源释放 |
| **SubtreeManager** | `SuspendSubtree(pid) (int, error)` | 挂起进程及其所有运行中的后代 |
|  | `ResumeSubtree(pid) (affected, skipped int, err error)` | 继续进程及其已挂起的后代 |
| **SignalManager** | `Signal(pid, sig) error` | 投递信号 |
|  | `SigBlock(pid, sig) error` / `SigUnblock(pid, sig) error` | 阻塞和解除阻塞信号；仅内核内部，没有命令或工具使用 |
| **SupervisorManager** | `SpawnSupervisor(spec) (PID, error)` | 创建 Supervisor 树，用于 `init.yaml` 中的 `supervisors` |
| **MountManager** | `Mount(path, config) error` | 挂载 MCP 服务器到 `/mnt/mcp/` |
|  | `Acquire(path) error` | 为已有挂载增加一个持有者 |
|  | `Unmount(path) error` | 释放一个持有者；最后一个释放时关闭连接 |
|  | `UnmountAll() error` | 卸载所有 MCP（Shutdown 时调用） |
|  | `ListMounts() []MCPMount` | 列出当前挂载 |

编译时接口合规检查确保 `KernelImpl` 满足 `ProcessManager` 约束：

```go
var _ ProcessManager = (*KernelImpl)(nil)
```

### 1.3 KernelCallbacks 回调机制

`KernelCallbacks` 是内核到 CLI/UI 层的通知通道，解耦内核与展示逻辑：

```go
type KernelCallbacks interface {
    OnSpawn(pid types.PID, intent, provider, model, uuid string)
    OnStep(pid types.PID, step int, total int)
    OnStepComplete(pid types.PID, step int, action string, summary string, hasError bool, durationMs float64)
    OnComplete(pid types.PID, result string, exit ExitStatus)
    OnError(pid types.PID, err error)
    OnAskUser(pid types.PID, requestID string, questions []byte) ([]byte, error)
    OnStemDiff(pid types.PID, matches []StemMatchResult, selected []string, fromMemory bool)
    OnThinking(pid types.PID, step int, text string)
}
```

| 回调 | 触发时机 | 用途 |
|------|---------|------|
| OnSpawn | 进程注册到进程表后 | CLI 显示 `[kernel] spawning PID N (uuid: …, provider/model)...` |
| OnStep | 每次 reasonStep 循环开头 | CLI 显示 `[agent/N] reasoning step X...`（仅 `--verbose`） |
| OnStepComplete | 一步完成后 | CLI 显示 `[agent/N] step X: 摘要` |
| OnThinking | LLM 思考期间 | CLI 显示思考指示 |
| OnStemDiff | 默认 Agent 选择 Skill 时 | CLI 显示所选 Skill |
| OnAskUser | 智能体提问时 | CLI 询问用户并返回答案 |
| OnComplete | 进程结束后 | CLI 显示最终结果和退出码 |
| OnError | 进程以错误结束时 | CLI 显示错误信息 |

传入 `nil` 可关闭回调（静默模式），适用于测试和嵌入式集成。

### 1.4 数据流：从 Spawn 到完成

一次完整的智能体执行遵循以下数据流：

```
CLI 层                    内核层                   VFS/驱动层
  │                        │                         │
  │  Spawn(intent, agent)  │                         │
  ├───────────────────────>│                         │
  │                        │  CtxAlloc(0)            │
  │                        ├────────────────────────>│ context.Manager
  │                        │                         │
  │                        │  设置提示词各段         │
  │                        ├────────────────────────>│ context.Manager
  │                        │                         │
  │                        │  Open(/dev/llm/...)     │
  │                        ├────────────────────────>│ vfs.DeviceRegistry
  │                        │                         │
  │                        │  [启动推理 goroutine]    │
  │                        │                         │
  │     OnSpawn(pid, provider, model) │                         │
  │<───────────────────────│                         │
  │                        │                         │
  │                     ┌──┤ reasonStep 循环         │
  │     OnStep(step 1)  │  │                         │
  │<────────────────────┤  │  BuildPrompt(cid)       │
  │                     │  ├────────────────────────>│ context.Manager
  │                     │  │                         │
  │                     │  │  Write(llmFD, req)      │
  │                     │  ├────────────────────────>│ /dev/llm/...
  │                     │  │                         │
  │                     │  │  Read(llmFD)            │
  │                     │  ├────────────────────────>│ /dev/llm/...
  │                     │  │                         │
  │                     │  │  [读取工具调用]         │
  │                     │  │                         │
  │                     │  │  对每个工具调用:        │
  │                     │  │  Open/Write/Read/Close   │
  │                     │  ├────────────────────────>│ /dev/fs, /dev/shell, ...
  │                     │  │                         │
  │                     │  │  AppendToolResult(cid)   │
  │                     │  ├────────────────────────>│ context.Manager
  │                     │  │                         │
  │                     └──┤ 没有工具调用 → 完成     │
  │                        │                         │
  │                        │  finishProcess(exit)     │
  │   OnComplete(result)   │                         │
  │<───────────────────────│                         │
  │                        │                         │
  │  Reap（IPC Server）    │                         │
  ├───────────────────────>│  reapProcess 序列       │
  │                        ├────────────────────────>│ CtxFree, CloseAll, ...
```

### 1.5 扩展路径

**添加新 syscall：**

1. 在 `kernel/` 中定义新接口（如 `type FooManager interface { ... }`）
2. 在 `KernelImpl` 上实现方法
3. 添加编译时检查：`var _ FooManager = (*KernelImpl)(nil)`
4. 用 `emitEvent` 发出事件，使 strace 能显示该调用
5. 添加 IPC method（`ipc/protocol.go`）使 CLI 可调用

**添加新设备驱动：**

1. 实现 `vfs.VFSFileFactory` 函数
2. 如果要让智能体通过工具使用该设备，在驱动上实现 `ToolDescriptor`
3. 在 `cmd/rnix/main.go` 的初始化代码中调用 `devReg.RegisterWithDriver(path, factory, driver)`
4. VFS 自动处理 Open/Read/Write/Close 路由

---

## 2. 进程模型

### 2.1 Process 结构体设计

`Process` 定义于 `kernel/process.go`，是 Rnix 进程的完整运行时表示。最重要的字段按功能分组如下：

**身份与状态（不可变 / mu 保护）：**

| 字段 | 类型 | 说明 |
|------|------|------|
| PID | `types.PID` | 全局唯一，创建后不可变 |
| UUID | `string` | UUID v7——跨 daemon 重启保持全局唯一，时间有序 |
| PPID | `types.PID` | 父进程 PID，孤儿进程被 reparent 时可修改 |
| State | `types.ProcessState` | 状态机当前状态，mu 保护 |
| Intent | `string` | 创建时的意图描述，不可变 |
| Skills | `[]string` | 加载的 Skill 名称列表 |
| Children | `[]types.PID` | 子进程 PID 列表 |
| CreatedAt | `time.Time` | 进程创建时间（用于 elapsed 和 strace 时间戳） |
| Exit | `*ExitStatus` | 进程结束或挂起时设置，记录退出状态 |

**资源与通道：**

| 字段 | 类型 | 说明 |
|------|------|------|
| FDTable | `map[types.FD]vfs.VFSFile` | 文件描述符表（VFS 内部管理实际状态） |
| DebugChan | `chan types.SyscallEvent` | 缓冲 256，strace 追踪通道 |
| LogChan | `chan types.LogEntry` | 缓冲 256，推理日志通道 |
| Done | `chan ExitStatus` | 缓冲 1，进程退出信号 |
| CtxID | `types.CtxID` | 关联的上下文空间 ID |

**推理状态：**

| 字段 | 类型 | 说明 |
|------|------|------|
| Result | `string` | 最终推理输出 |
| TokensUsed | `int` | 累计 token 消耗 |
| ContextBudget | `int` | 单步可发送的最大 prompt，单位 token（0 = 无限制） |
| MaxTokens / MaxCost | `int64` / `float64` | 整个进程的预算（0 = 无限制） |
| AllowedTools / AllowedDevices | `[]string` | 工具与设备白名单（空 = 全部允许） |
| MCPMounts | `[]string` | 自动挂载的 MCP 路径 |

**挂起（由 mu 保护）：**

| 字段 | 类型 | 说明 |
|------|------|------|
| SuspendReason | `string` | 挂起原因；运行中为空 |
| pausedAt | `time.Time` | 本次挂起开始的时间；未挂起时为零值 |

**同步原语：**

| 字段 | 类型 | 说明 |
|------|------|------|
| mu | `sync.Mutex` | 保护所有可变状态 |
| cancel | `context.CancelFunc` | 取消推理 goroutine |
| ctx | `context.Context` | 推理 goroutine 的上下文 |
| wg | `sync.WaitGroup` | 等待推理 goroutine 完成 |
| reapOnce | `sync.Once` | 确保 reapProcess 只执行一次 |

### 2.2 状态机

进程状态只能按固定规则转移。除 Running ⇄ Suspended 外不允许回退：

```
Created ──Start()──→ Running ──Terminate()──→ Zombie ──Reap()──→ Dead
                      │   ▲                                       ▲
              suspend ▼   │ resume                                │
                     Suspended ───────────── kill ────────────────┘
```

| 转移 | 方法 | 触发条件 |
|------|------|---------|
| Created → Running | `Start()` | 推理 goroutine 启动 |
| Running → Zombie | `Terminate(exit)` | 推理完成/出错/超时/Kill |
| Running → Suspended | `suspendProcess` | 用户暂停、达到限制（预算、上下文、provider 额度、循环）或 daemon 停止 |
| Suspended → Running | `ResumeSubtree` / resume | 在同一个进程中继续 |
| Suspended → Dead | Kill | 已没有需要等待的 goroutine，因此跳过 Zombie |
| Zombie → Dead | `Reap()` | spawn 流结束、Wait 调用或自动 reaper 清理 |

状态转移逻辑使用 `validTransitions` 表驱动：

```go
var validTransitions = map[types.ProcessState][]types.ProcessState{
    types.StateCreated:   {types.StateRunning},
    types.StateRunning:   {types.StateZombie, types.StateSuspended},
    types.StateZombie:    {types.StateDead},
    types.StateSuspended: {types.StateRunning, types.StateDead},
}
```

非法转移返回 `*SyscallError`（`ErrInternal`）。`transitionLocked` 在持有 mu 的情况下检查转移合法性，确保并发安全。

### 2.3 PID 分配策略

PID 使用包级 `atomic.Uint64` 全局递增分配：

```go
var pidCounter atomic.Uint64

func nextPID() types.PID {
    return types.PID(pidCounter.Add(1))
}
```

设计决策：

- **不回收**：PID 单调递增，永不复用。这简化了进程引用的生命周期管理——持有旧 PID 的引用不会意外指向新进程。
- **从 1 开始**：PID 0 保留给"内核/init"虚拟进程，CLI 直接 Spawn 的顶层进程 PPID 为 0。daemon 重启后从已记录的最大 PID 继续。
- **原子操作**：无需加锁，多个并发 Spawn 安全。

### 2.4 goroutine 生命周期管理

每个进程拥有一个**专属推理 goroutine**，在 Spawn 中启动：

```go
proc.wg.Go(func() {
    defer k.recoverProcessPanic(proc)
    defer func() { _ = k.vfs.CloseAll(proc.PID) }()
    _ = proc.Start()    // Created → Running
    // ...
    k.reasonStep(proc, llmFD, opts)
})
```

关键约束：

1. **wg 追踪**：`wg.Go` 追踪该 goroutine，reapProcess 中的 `wg.Wait()` 等待它退出。
2. **context.Cancel 取消**：Kill 调用 `proc.Cancel()`，同时中止正在进行的 LLM 请求。SIGTERM 还会启动宽限期（默认 10 秒），到期后内核升级为 SIGKILL。
3. **defer CloseAll**：goroutine 退出前关闭所有打开的 VFS 文件描述符。
4. **暂停与恢复**：SIGPAUSE 同样取消 context，等待 goroutine 退出，保存检查点，再把进程转为 Suspended。恢复时重新打开 LLM 设备，并启动新的 goroutine，从最后完成步骤的下一步继续。挂起时间不计入耗时，心跳监控器只检查 Running 进程。

### 2.5 资源释放顺序

`reapProcess`（定义于 `kernel/reap.go`）执行严格的资源释放序列。通过 `reapOnce` 确保幂等——Wait 和自动 reaper 可能并发调用，只有第一个执行：

| 步骤 | 操作 | 目的 |
|------|------|------|
| 1 | `handleOrphanChildren(proc)` | 运行中和已挂起的子进程 reparent 到 PID 0，Zombie 子进程推入 reapCh |
| 2 | `proc.Cancel()` | 取消 context，通知推理 goroutine 停止 |
| 3 | `proc.wg.Wait()` | 等待推理 goroutine 退出（其 defer 会调用 CloseAll） |
| 4 | 关闭步骤、事件和原始记录的写入器 | 写完磁盘文件，包括 `process-meta.json` |
| 5 | `close(DebugChan)`、`close(LogChan)` | 先 nil 化再 close，防止与 emitEvent 竞态 |
| 6 | 清理其余内核状态 | 信号状态及其他进程级结构 |
| 7 | `CtxFree(CtxID)` | 保存 `ctx-profile.json`，然后释放上下文空间 |
| 8 | `proc.Reap()` | Zombie → Dead 状态转移 |
| 9 | 保存 `proc-info.json` | 最终的进程信息 |

步骤顺序至关重要：必须先处理孤儿子进程（步骤 1），再停止 goroutine（步骤 2-3），再关闭文件和通道（步骤 4-5），最后释放资源（步骤 6-9）。

MCP 挂载在更早的时候、即进程结束时释放。Dead 进程在进程表中保留 60 秒，然后转入历史。没有人等待的 Zombie 会被自动回收。

### 2.6 并发模型

并发的单位是**进程**：每个进程有自己的 goroutine、PID、上下文空间和 FD 表。智能体通过创建子进程来并行工作，最多嵌套 4 层。子进程之间不共享内存；子进程结束时把结果返回给父进程。

进程之间的协作方式见 [IPC 与并发](/zh/guide/ipc-and-concurrency)。

### 2.7 信号系统

Rnix 有 5 种信号：

| 信号 | 行为 |
|------|------|
| SIGTERM | 取消 context；宽限期过后升级为 SIGKILL |
| SIGKILL | 取消 context |
| SIGINT | 取消 context |
| SIGPAUSE | 挂起进程及其运行中的后代 |
| SIGRESUME | 继续进程及其已挂起的后代 |

向 Suspended 进程发送终止类信号时，它直接转为 Dead。

---

## 3. 驱动层

### 3.1 VFS 设备注册机制

VFS（虚拟文件系统）是 Rnix 的资源抽象层。所有外部资源——LLM、文件系统、Shell、MCP 工具——统一表现为可 Open/Read/Write/Close 的"文件"。

**核心抽象（`vfs/vfs.go`）：**

```go
type VFSFile interface {
    Read(length int) ([]byte, error)
    Write(ctx context.Context, data []byte) error
    Close() error
    Stat() (FileStat, error)
}

type VFSFileFactory func(subpath string, flags OpenFlag, workDir string) (VFSFile, error)
```

**设备注册表（`vfs/dev.go`）：**

`DeviceRegistry` 管理路径到工厂的映射，并记住各个驱动，以便发现它提供的工具：

```go
type DeviceRegistry struct {
    registry  *xsync.Registry[VFSFileFactory]
    driverMap *xsync.SyncMap[string, any]
}
```

- `Register(path, factory)` / `RegisterWithDriver(path, factory, driver)`：注册设备（路径唯一，重复注册报错）
- `Unregister(path)`：反注册设备（MCP Unmount 时使用）
- `Open(path, flags, workDir)`：先精确匹配，再最长前缀匹配（`/dev/fs/src/main.go` 匹配 `/dev/fs`）

**路径解析策略：**

1. 精确匹配：`Open("/dev/fs", ...)` → factory("", flags, workDir)
2. 最长前缀匹配：`Open("/dev/fs/src/main.go", ...)` → factory("/src/main.go", flags, workDir)

这使设备驱动可以处理子路径——例如 `/dev/fs` 驱动以进程的工作目录为基准解析 subpath。

**FD 表：**

每个进程在 VFS 层拥有独立的 FD 表（`fdTable`），FD 从 3 开始分配（0/1/2 保留给 stdin/stdout/stderr 的语义对齐）。FD 表由 VFS 管理，不是 Process 结构体直接持有——Process.FDTable 仅用于跟踪 FD 是否存在。

### 3.2 已注册设备

系统启动时在 `cmd/rnix/main.go` 中注册以下设备：

| 设备路径 | 驱动包 | 描述 |
|----------|--------|------|
| `/dev/llm/{provider}` | `drivers/llm` | LLM 调用，`providers.yaml` 中每个 provider 对应一个设备 |
| `/dev/fs` | `drivers/fs` | 读取、写入、编辑和搜索宿主文件 |
| `/dev/shell` | `drivers/shell` | Shell 命令执行 |
| `/dev/web` | `drivers/web` | 网页抓取与搜索 |
| `/dev/lsp` | `drivers/lsp` | 语言服务器查询 |
| `/dev/tasks` | `drivers/tasks` | 任务列表 |
| `/dev/memory/commit`、`/profile`、`/recall` | `drivers/memory` | 长期记忆 |
| `/dev/skills/manage` | `drivers/skills` | Skill 管理 |
| `/dev/intent` | `drivers/intent` | 意图编排 |
| `/dev/tty` | `drivers/tty` | 向用户提问 |
| `/dev/cron` | `drivers/cron` | 定时任务 |
| `/proc` | `vfs.ProcFS` | 动态进程信息（`/proc/{pid}/status`、`intent`、`context`），只读 |

此外，MCP 服务器在 Spawn 时挂载到 `/mnt/mcp/{pid}-{server}`。

### 3.3 LLMDriver 接口

LLMDriver 定义于 `drivers/llm/driver.go`，是 LLM 能力的抽象：

```go
type LLMDriver interface {
    Call(ctx context.Context, req LLMRequest) (*LLMResponse, error)
    Stream(ctx context.Context, req LLMRequest) (<-chan StreamEvent, error)
    Info() DriverInfo
}
```

**LLMRequest（主要字段）：**

| 字段 | 类型 | 说明 |
|------|------|------|
| Intent | `string` | 用户意图 |
| SystemPrompt | `string` | 系统提示词 |
| Messages | `[]Message` | 对话历史 |
| Tools | `[]ToolDef` | 模型可调用的工具 |
| Model | `string` | 模型标识（空 = 驱动默认） |
| ReasoningEffort | `string` | 推理强度，原样传递（空 = 驱动默认） |
| MaxTurns | `int` | 最大交互轮次 |
| TimeoutMs | `int64` | 超时毫秒数 |

**LLMResponse（主要字段）：**

| 字段 | 类型 | 说明 |
|------|------|------|
| Content | `string` | LLM 输出内容 |
| ToolCalls | `[]ToolCall` | 模型要调用的工具 |
| StopReason | `string` | 模型停止的原因 |
| TokensUsed | `int` | 本次消耗 token 数 |
| InputTokens / OutputTokens / CachedInputTokens | `int` | 明细（provider 上报时才有） |

`providers.yaml` 中 provider 的 `driver` 字段决定使用哪个实现：

| 类型 | `driver` 取值 |
|------|---------------|
| API | `openai`（及兼容端点）、`openai-responses`、`anthropic`、`gemini` |
| CLI | `claude-cli`、`cursor-cli`、`codex-cli`、`qwen-cli` |

CLI 驱动会启动外部程序，由它用自己的工具运行自己的智能体循环。

添加新 LLM 驱动只需实现 `LLMDriver` 接口，并在 `drivers/llm/factory.go` 中创建它。Spawn 按以下顺序选择设备路径：`--provider`、agent.yaml 的 `models.provider`、配置的 `default_provider`。reasonStep 通过 VFS Read/Write 与 LLM 交互，不直接依赖具体驱动实现。详见 [LLM 提供商](/zh/guide/llm-providers)。

### 3.4 MCP 挂载机制

MCP（Model Context Protocol）集成通过动态挂载实现，使 MCP 工具以 VFS 路径暴露给智能体。

**MCPTransport 接口（`vfs/mcp.go`）：**

```go
type MCPTransport interface {
    Connect(ctx context.Context) error
    Call(ctx context.Context, method string, params json.RawMessage) (json.RawMessage, error)
    Close() error
    Ping(ctx context.Context) error
    // 以及状态方法：Status、Alive、ToolCount、ResourceCount 等
}

type TransportFactory func(config MCPConfig) (MCPTransport, error)
```

接口定义在 `vfs` 包中（而非 `drivers/mcp`），这是**依赖反转**的设计——vfs 定义接口，drivers/mcp 提供实现，避免 vfs → drivers 的反向依赖。

**MountManager（接口定义于 `kernel/kernel.go`，实现于 `vfs/mount.go` 的 `vfs.MountManager` 结构体）：**

Mount 流程：
1. `TransportFactory(config)` → 创建 transport
2. `transport.Connect(ctx)` → 建立连接（默认 5 秒超时，可按服务器配置）
3. `mcpFileFactory(transport)` → 创建 VFSFileFactory
4. `devReg.RegisterWithDriver(path, factory, mount)` → 注册到设备注册表

挂载使用引用计数：恢复或分叉出的进程使用同一路径时，通过 `Acquire` 增加一个持有者。

Unmount 流程（最后一个持有者释放时）：
1. 从 mounts 表移除
2. `devReg.Unregister(path)` → 从设备注册表移除
3. `transport.Close()` → 关闭连接

**VFS 子路径映射：**

挂载点下的子路径映射到 MCP 协议操作：

| VFS 路径 | MCP 操作 | Read 行为 | Write 行为 |
|----------|----------|----------|------------|
| `/mnt/mcp/{mount}/` | — | 返回 `["tools","resources"]` | — |
| `/mnt/mcp/{mount}/tools` | `tools/list` | 返回工具列表 | — |
| `/mnt/mcp/{mount}/tools/{name}` | `tools/call` | 返回刚写入的那次调用的结果 | 发起工具调用 |
| `/mnt/mcp/{mount}/resources` | `resources/list` | 返回资源列表 | — |
| `/mnt/mcp/{mount}/resources/{uri}` | `resources/read` | 读取资源内容 | — |

### 3.5 Agent 自动挂载生命周期

Agent 的 `agent.yaml` 可声明 MCP 依赖。Spawn 时自动处理：

1. **挂载**：遍历 `agent.MCPConfigs`，为每个 MCP 服务器执行 `Mount("/mnt/mcp/{pid}-{serverName}", config)`
2. **白名单注入**：挂载路径自动添加到 `proc.AllowedDevices`
3. **失败回滚**：任一 MCP 挂载失败则回滚已挂载的路径，释放上下文，返回错误
4. **自动卸载**：`finishProcess` 在进程结束时逐个释放挂载，卸载失败不阻塞进程退出

---

## 4. 上下文管理

### 4.1 Context 结构体

`Context` 定义于 `context/context.go`，表示一个独立的对话空间：

```go
type Context struct {
    ID           types.CtxID
    SystemPrompt string
    Sections     *SectionRegistry // 设置后由它生成系统提示词
    Messages     []Message
    MaxSize      int              // 消息数上限，0 = 不限
    TokenLimit   int              // 压缩所依据的 token 容量
    // ...
}

type Message struct {
    Role            Role             `json:"role"`
    Content         string           `json:"content"`
    ToolCallID      string           `json:"tool_call_id,omitempty"`
    IsError         bool             `json:"is_error,omitempty"`
    ToolCalls       []ToolCall       `json:"tool_calls,omitempty"`
    ReasoningBlocks []ReasoningBlock `json:"reasoning_blocks,omitempty"`
    Reasoning       string           `json:"reasoning,omitempty"`
}
```

Role 枚举：`system`、`user`、`assistant`、`tool`。

MaxSize 限制消息数量，默认不限；可用 `agent.yaml` 的 `ctx_size` 设置上限。容量改由 token 管理：估算用量达到 TokenLimit 的 80% 时，内核会压缩对话。TokenLimit 是 `providers.yaml` 中该模型 `context_window` 的 9/10，未配置时为 200,000。

### 4.2 Manager 方法

`Manager` 管理上下文的完整生命周期，方法分为三类：

**分配与释放：**

| 方法 | 签名 | 说明 |
|------|------|------|
| CtxAlloc | `(size int) (CtxID, error)` | 分配上下文，size 为消息数上限（0 = 不限） |
| CtxFree | `(cid CtxID) error` | 释放上下文（在 reapProcess 中） |

**内容操作：**

| 方法 | 签名 | 说明 |
|------|------|------|
| SetSystemPrompt / SetSections | `(cid, ...) error` | 以文本或分段形式设置系统提示词 |
| AppendMessage | `(cid, role, content) error` | 追加对话消息 |
| AppendAssistantWithToolCalls | `(cid, content, reasoning, blocks, toolCalls) error` | 追加带工具调用的 LLM 响应 |
| AppendToolResult / AppendToolError | `(cid, toolCallID, content) error` | 追加工具执行结果或错误 |
| Compact | `(cid, opts) (*CompactResult, error)` | 用摘要替换较早的历史 |
| CtxWrite | `(cid, offset, data) error` | 低级写入（offset=0 追加，>0 覆盖） |
| CtxRead | `(cid, offset, length) ([]byte, error)` | 低级读取（JSON 序列化） |

**查询：**

| 方法 | 签名 | 说明 |
|------|------|------|
| BuildPrompt | `(cid) (*PromptResult, error)` | 组装完整 LLM prompt |
| GetContextSummary | `(ctxID) (string, error)` | `/proc/{pid}/context` 的摘要 |

### 4.3 Prompt 组装流程

`BuildPrompt` 返回 `PromptResult`，包含 `SystemPrompt` 和 `Messages` 两个字段。reasonStep 将其组装为 LLM 请求：

1. **系统提示词构建**（Spawn 阶段）：
   - 提示词由多个命名分段组成：通用规则、Agent 指令（`instructions.md`；spawn 请求自带的系统提示词放在它前面）、`AGENTS.md`、记忆、环境信息、已加载的 Skill 等
   - Skill 正文在发送请求时加入；Claude Code CLI 则以文件形式接收
   - **`AGENTS.md` 注入** — Spawn 读取最近的 `AGENTS.md`（向上查找到项目根为止），注入到 **Agent 指令之后、记忆之前**。只认 `AGENTS.md`（绝不回退读 `CLAUDE.md`）；超过 64 KiB 的内容会被截断。该文件只在 spawn 时读一次，以保护 prompt 缓存命中率。在 `agent.yaml` 中设 `project_doc: false` 可按 agent 禁用。详见 [AGENTS.md 注入](/zh/guide/agents-and-skills)。（`kernel/sections.go`、`internal/config/agentsmd.go`）

2. **消息历史累积**（reasonStep 循环）：
   - 初始：AppendMessage(user, intent)
   - 每轮带工具调用的 LLM 响应：AppendAssistantWithToolCalls
   - 工具调用结果：AppendToolResult(toolCallID, result)

3. **发送给 LLM**：
   - `BuildPrompt(cid)` → PromptResult（SystemPrompt + Messages 快照）
   - 与模型、工具等设置一起序列化为请求
   - 写入 LLM VFS 设备

### 4.4 Token 预算管理

两类预算防止进程过度消耗 LLM 资源：

| 预算 | 限制对象 | 配置位置 | 达到时 |
|------|----------|----------|--------|
| `context_budget` | 单步的 prompt 大小 | `agent.yaml`，或 `init.yaml` 中 supervisor 的子进程；否则取模型 `context_window` 的 9/10 | 先压缩一次上下文；仍然过大则以 `context_full` 挂起进程 |
| `max_tokens` / `max_cost` | 整个进程的 token 总量 / 美元费用 | `agent.yaml`；`max_tokens` 也可写在 `compose.yaml` | 以 `budget_exhausted` 挂起进程 |

给出最终答案的那一步不会被打断：此时超限只产生警告。CLI provider 上报的是整个会话的总量，因此 `context_budget` 对它们不生效。

挂起的进程保留已有进度，可用 `rnix resume` 继续。

退出码约定：
- **0** — 正常完成
- **1** — 错误（LLM 失败、超时、被终止等）
- **2** — 已挂起（如 `budget_exhausted`、`quota_exhausted`），或达到最大轮次
- **3** — 因上下文已满而挂起（`context_full`）

### 4.5 上下文与进程的生命周期绑定

上下文的生命周期严格绑定到拥有它的进程：

| 进程事件 | 上下文操作 |
|---------|-----------|
| Spawn 开始 | `CtxAlloc(0)` 分配上下文 |
| Spawn 失败（MCP 挂载出错等） | `CtxFree(cid)` 立即释放 |
| reasonStep 循环 | 持续追加消息 / BuildPrompt |
| 挂起 | 保留上下文，同时写入检查点 |
| reapProcess | `CtxFree(cid)` 最终释放 |

---

## 5. 步骤记录系统

### 5.1 StepRecord

每个 `reasonStep` 迭代都会记录为一条步骤记录，捕获完整的执行数据用于调试和分析。主要 JSON 字段：

| 字段 | 说明 |
|------|------|
| `step` | 步骤序号 |
| `timestamp` | 自进程启动以来的时间 |
| `messages` / `message_count` | 本步骤发送的 LLM 消息 |
| `raw_response` | LLM 响应 |
| `action` | 动作类型（`tool_call`、`plan`、`spawn`、`complete`、`specialize`、`replan`、`text`、`error` 等） |
| `summary` | 步骤摘要 |
| `tool_path`、`tool_input`、`tool_result`、`tool_error` | 工具调用数据 |
| `tool_calls` | 本步骤的所有工具调用（如有） |
| `input_tokens`、`output_tokens`、`cached_input_tokens`、`reasoning_tokens` | token 用量 |
| `stop_reason` | 模型停止的原因 |

### 5.2 StepWriter

`StepWriter` 以 NDJSON（每行一个 JSON 对象）格式将记录持久化到磁盘：

```
~/.local/share/rnix/projects/<项目>/steps/<uuid>/steps.jsonl
```

已结束进程的文件默认在一天后压缩为 `.zst`。

目录以进程 UUID 为键，即使 daemon 重启也能跨会话访问历史步骤数据。

### 5.3 IPC 方法

两个 IPC 方法暴露步骤数据：

| 方法 | 类型 | 说明 |
|------|------|------|
| `get_step_detail` | 请求-响应 | 按 PID 或 UUID 和步骤号检索单个步骤记录 |
| `list_steps` | 请求-响应 | 列出进程的所有步骤摘要 |

这些方法为 Dashboard 的历史视图和 LLM 对话查看器提供数据支持。

---

## 延伸阅读

- [核心概念](/zh/guide/concepts) — 建立 Rnix 的心智模型
- [参考手册](/zh/reference/) — 精确的 API 签名和参数细节
- [教程](/zh/tutorials/) — 手把手实战操作
  - [编写第一个 Skill](/zh/tutorials/writing-first-skill)
  - [调试第一个 bug](/zh/tutorials/debugging-first-bug)
  - [组合多智能体工作流](/zh/tutorials/composing-multi-agent-workflow)
