# IPC 与并发

Rnix 的智能体以进程的形式协作：父进程创建子进程，一个进程的输出通过管道传给下一个，信号用来控制运行中的进程。智能体之间没有直接发消息的功能，进程之间也不共享内存。

---

## 子进程

并发的单位是**进程**。每个进程独立运行，有自己的 PID、对话上下文和 FD 表。

智能体通过 `Agent` 工具启动子进程。子进程的结果作为工具结果返回给父进程，由父进程决定如何使用。最多可嵌套 4 层，且子进程的工具权限不会超过父进程。

要运行多个有依赖关系的智能体，请使用 [Compose](/zh/guide/compose)。要让 LLM 把目标拆成子任务，请使用[意图系统](/zh/guide/intent-system)。

---

## 管道

在 AgentShell 中，`|` 把一个智能体的结果传给下一个：

```bash
spawn "Analyze code" --agent=analyst | spawn "Generate docs"
```

第二个智能体在第一个结束后启动，第一个的结果会放在它的意图之前：

```
[PIPE_INPUT]
<第一个智能体的结果>
[/PIPE_INPUT]

Generate docs
```

完整语法见 [AgentShell](/zh/guide/agentshell)。

---

## 信号系统

Rnix 有五种信号：

| 信号 | 值 | 效果 |
|------|-----|------|
| `SIGTERM` | 1 | 停止进程；10 秒后仍未退出则强制终止 |
| `SIGKILL` | 2 | 立即停止进程 |
| `SIGINT` | 3 | 中断进程 |
| `SIGPAUSE` | 4 | 挂起进程及其运行中的后代 |
| `SIGRESUME` | 5 | 继续进程及其已挂起的后代 |

`rnix kill <pid>` 发送的是 `SIGTERM`。

### 暂停与恢复

暂停会取消正在进行的 LLM 请求，保存检查点，并把进程转为 Suspended 状态。恢复后从最后完成步骤之后继续。

| 操作 | 方式 |
|------|------|
| 暂停进程及其后代 | Dashboard 的 `p` 键，或 IPC 方法 `pause_subtree` |
| 恢复进程及其后代 | Dashboard 的 `r` 键，或 IPC 方法 `resume_subtree` |
| 挂起单个进程 | `rnix suspend <pid>` |
| 按 UUID 恢复 | `rnix resume <uuid>` |

挂起时间不计入耗时，挂起的进程也不会被检查是否卡死。详见[进程恢复](/zh/guide/process-resume)。

IPC 方法 `signal_tree` 向进程及其所有后代发送任意信号，并返回受影响的进程数。

---

## 同步等待

`rnix wait <pid>` 会阻塞至进程到达终止状态，随后传播其退出码，为外部工具提供一个 Unix `waitpid` 风格的 join 点，可等待**任意**进程——不限于它自己 spawn 的进程。已结束的进程会立即从历史中返回。`--timeout` 为等待设定上限（超时则以退出码 124 退出，进程继续运行），`--json` 输出机器可读结果。挂起的进程不算结束，等待会持续到它恢复并结束为止。

完整标志与输出格式见 [CLI 参考](/zh/reference/cli)。

## 将外部进程挂入进程树

从运行中的 Rnix 进程**外部**启动的进程——例如一个 shell 脚本调用 `rnix`——默认在进程树中没有父节点。`--parent <pid>` spawn 选项（也可通过 `RNIX_PARENT_PID` 环境变量设置）会把这样的进程挂到进程树中正确的位置，使 Dashboard 显示准确的父子关系，且 spawn 深度限制依然适用。

它与 `rnix wait` 互补：外层脚本可用 `--parent` spawn 任务，再对返回的 PID 执行 `rnix wait` 同步 join。

---

## 相关文档

- [核心概念](/zh/guide/concepts) — 进程模型与 VFS 基础
- [Compose 编排](/zh/guide/compose) — 多智能体 DAG 工作流
- [架构](/zh/guide/architecture) — 内核内部与进程模型
- [IPC 参考](/zh/reference/ipc) — 协议方法与消息格式
