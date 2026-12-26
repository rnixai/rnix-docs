## 7. 进程模型参考

### 7.1 ProcessState 状态机

```
Created ──Start()──→ Running ──Terminate()──→ Zombie ──Reap()──→ Dead
                      │   ▲                                       ▲
              suspend ▼   │ resume                                │
                     Suspended ───────────── kill ────────────────┘
```

| 常量 | 值 | 字符串表示 | 说明 |
|------|-----|---------|------|
| `StateCreated` | `0` | `"created"` | 进程对象已分配，推理未开始 |
| `StateRunning` | `1` | `"running"` | 推理循环执行中 |
| `StateZombie` | `2` | `"zombie"` | 推理已结束，等待资源回收 |
| `StateDead` | `3` | `"dead"` | 所有资源已释放 |
| `StateSuspended` | `4` | `"suspended"` | 推理已停止并保存进度（暂停、达到限制或 daemon 停止），可恢复 |

### 7.2 状态转移规则

**合法转移：**

| 起始状态 | 目标状态 | 触发条件 |
|---------|---------|---------|
| Created | Running | `Start()` — 推理 goroutine 启动 |
| Running | Zombie | `Terminate()` — 完成/错误/超时/Kill |
| Running | Suspended | 用户暂停、达到限制，或 daemon 正在停止（见 7.6） |
| Suspended | Running | 恢复 — 新的推理 goroutine 从最后完成步骤之后继续 |
| Suspended | Dead | 收到终止类信号；没有需要等待的 goroutine，因此跳过 Zombie |
| Zombie | Dead | `Reap()` — spawn 流结束、`Wait` 调用或自动 reaper |

**非法转移：** 所有其他组合均为非法。尝试非法转移返回 `*SyscallError`（`INTERNAL`）。

`StateDead` 是冻结状态而非终态——其落盘数据在被垃圾回收前始终可被 resume（参见[进程恢复](/zh/guide/process-resume)）。

### 7.3 ExitStatus 结构

```go
type ExitStatus struct {
    Code   int    // 0 = 正常退出，非零 = 异常
    Reason string // 人类可读的退出原因
    Result string // 进程的最终输出
    Err    error  // 底层错误（正常退出时为 nil）
}
```

**常见退出原因：**

| Code | Reason | 说明 |
|------|--------|------|
| `0` | `"completed"` | 正常完成 |
| `1` | `"completed_with_N_failed_children"` | 已完成，但有 N 个子进程失败 |
| `1` | `"unexpected exit"` | 意外退出 |
| `1` | `"max steps exceeded"` | 超过最大推理步数 |
| `1` | `"interrupted"` | daemon 在进程记录结果之前就已结束 |
| `1` | `"context cancelled"` | 被信号停止 |
| `1` | `"SIGTERM while suspended"` | 挂起期间被终止（信号名随实际信号变化） |
| `1` | 错误描述 | 推理过程中出错 |
| `2` | `"max_turns_reached"` | LLM 驱动达到轮次上限 |
| `2` | `"suspended: <原因>"` | 已挂起，如 `suspended: budget_exhausted` |
| `3` | `"suspended: context_full"` | 因上下文已满而挂起 |

### 7.4 资源释放顺序

`reapProcess` 按以下严格顺序执行资源释放（通过 `sync.Once` 保证幂等）：

| 步骤 | 操作 | 说明 |
|------|------|------|
| 1 | `handleOrphanChildren` | Running 和 Suspended 子进程 reparent 到 PID 0；Zombie 子进程进入回收队列 |
| 2 | `Cancel()` | 取消进程 context（幂等） |
| 3 | `wg.Wait()` | 等待推理 goroutine 完成（goroutine 内部 defer 执行 `CloseAll` 关闭所有 FD） |
| 4 | 关闭记录写入器 | 写完 `steps.jsonl`、`events.jsonl` 和 `raw.jsonl`，写入 `process-meta.json` |
| 5 | `close(DebugChan)`、`close(LogChan)` | 先将各字段置 `nil`（持锁），然后关闭 channel |
| 6 | `CtxFree(CtxID)` | 保存 `ctx-profile.json`，然后释放上下文空间 |
| 7 | `Reap()` | 状态转移 Zombie → Dead |
| 8 | 持久化 `proc-info.json` | 最终的进程信息，供历史记录使用 |

Dead 进程在进程表中保留 60 秒，之后只能从历史中查看。没有人等待的 Zombie 会被自动回收。

### 7.5 Signal 定义

| 常量 | 值 | 说明 |
|------|-----|------|
| `SIGTERM` | `1` | 优雅关闭：取消进程；10 秒后仍未退出，内核升级为 `SIGKILL` |
| `SIGKILL` | `2` | 强制杀死 |
| `SIGINT` | `3` | 中断信号 |
| `SIGPAUSE` | `4` | 挂起进程及其运行中的后代 |
| `SIGRESUME` | `5` | 继续进程及其已挂起的后代 |

向 Zombie 或 Dead 进程发送终止类信号没有效果。Suspended 进程会直接转为 Dead，退出码为 1。

**SignalTree：** `SignalTree(pid, signal)` 向目标进程及其所有存活后代发送信号，跳过 zombie/dead 进程，并返回受影响的进程数。对应的 IPC 方法是 `signal_tree`。

### 7.6 挂起状态

挂起时会取消正在进行的 LLM 请求，等待推理 goroutine 退出，保存检查点，再把进程转为 `StateSuspended`。

| 字段 | 类型 | 说明 |
|------|------|------|
| `SuspendReason` | `string` | 挂起原因；运行中为空 |
| `pausedAt` | `time.Time` | 挂起开始的时间；未挂起时为零值 |

| `SuspendReason` | 起因 |
|------|------|
| `user_paused` | `SIGPAUSE`：Dashboard 的 `p` 键或 IPC 方法 `pause_subtree` |
| `user_suspended` | `rnix suspend <pid>` |
| `budget_exhausted` | 达到 `max_tokens` 或 `max_cost` |
| `context_full` | 上下文已满，压缩后空间仍不够 |
| `loop_detected` | 同一动作持续返回同样的结果 |
| `quota_exhausted` | provider 额度用尽 |
| `daemon_shutdown` | daemon 已停止；下一个 daemon 会自动恢复该进程 |

**关键行为：**

- **耗时冻结**：进程挂起期间耗时停止增长，恢复后也不计入挂起时间。
- **心跳监控器**：只监控 Running 进程，因此挂起的进程不会被报告为卡死。
- **子树**：已挂起、zombie 或 dead 的后代会被跳过。
- **显示**：Dashboard 进程树显示 `🟡`（ASCII 模式下为 `[S]`）；`rnix ps` 显示 `suspended`。

---

