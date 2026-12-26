# 监控与 Supervisor

Rnix 可以显示智能体正在做什么，在智能体卡住时发出警告，并在后台智能体停止时重新启动它们。

---

## rnix top — 实时监控器

```bash
rnix top
```

标题行显示活跃进程数、已用 token 和 daemon 的运行时间。下面每个进程一行：

| 列 | 说明 |
|----|------|
| PID / PPID | 进程与父进程 |
| STATE | 当前状态 |
| AGENT | 智能体名称 |
| TOKENS | 已用 token |
| ELAPSED | 运行时间 |

| 按键 | 操作 |
|------|------|
| `↑`/`↓` 或 `k`/`j` | 选择进程 |
| `Enter` | 打开该进程的 [仪表盘](/zh/guide/dashboard) |
| `K` | 终止进程，不会先确认 |
| `q` | 退出 |

画面每秒刷新两次。只需要一次性快照时，使用 `rnix ps`；`rnix ps -a` 还包括已结束的进程。

---

## 心跳监控器

从外部看，一次漫长的 LLM 调用和卡住的智能体没有区别。心跳监控器用来分辨二者：它每 30 秒检查一次，找出没有任何活动的时间已超过步骤超时的运行中进程。

监控器只负责观察。它写日志和事件，但从不停止进程。

### 卡死升级级别

每多一次检查仍无活动，级别就提高：

| 连续检测到的次数 | `ACTION` | 含义 |
|------------------|----------|------|
| 1–2 | `warn` | 该步骤耗时异常 |
| 3 | `cancel_step` | 可能应该取消该步骤 |
| 4 次及以上 | `suspend` | 可能应该挂起该进程 |

`ACTION` 列中的名称只是建议，不会执行。需要处理时，可自行用 `rnix suspend <pid>` 挂起进程，或用 `rnix kill <pid>` 结束它。进程恢复活动后，计数归零。

已暂停和已挂起的进程不检查。

### 查看状态

```
$ rnix heartbeat status
Heartbeat Monitor: running
Check Interval: 30s
Total Stalled Detected: 0

No stalled processes.
```

有卡死的进程时，会以表格列出 PID、UUID、检测次数、距上次心跳的时间和建议的动作。

仪表盘在 [详情面板](/zh/guide/dashboard#停顿显示) 和时间线中显示停顿。在 `rnix strace` 中，它们显示为带 `ProcessStalled` 或 `ProcessRecovered` 的 `HeartbeatMonitor` 事件。

### 配置

步骤超时为 5 分钟，可在 `agent.yaml` 中为单个智能体修改，例如用于思考时间很长的模型：

```yaml
step_timeout: "10m"   # "0" 关闭该智能体的卡死检测
```

检查间隔是固定的。

### Script-Runner 心跳

运行 [AgentShell](/zh/guide/agentshell) 脚本的进程在等待子进程时不算卡死。只有在没有活动、也没有存活的子进程时，才会报告。

---

## Daemon 状态

```
$ rnix daemon status
status:  running
version: ...
commit:  ...
built:   ...
socket:  /run/user/1000/rnix/rnix.sock
procs:   2 active / 5 total
providers:
  ...
```

最后一部分列出各提供商及其健康状态。daemon 未运行时，只显示 `status: stopped` 和 socket。`rnix daemon start` 和 `rnix daemon stop` 用于启动和停止 daemon；运行智能体的命令会自动启动它。

---

## rnix log — 推理日志

跟踪运行中的智能体在想什么、做什么：

```
$ rnix log 1
[rnix log] attached to PID 1
[  1.234] [think]  I need to look at the entry point first
[  1.301] [tool]   /dev/fs/main.go → package main ...
[  5.870] [output] The program has three parts ...
[rnix log] detached from PID 1 (process exited)
```

| 选项 | 说明 |
|------|------|
| `--filter think` | 只显示一类：`think`、`tool` 或 `output` |
| `--json` | 每行一个 JSON 对象 |

`rnix log` 只适用于运行中的进程。已结束的进程请使用 [`rnix strace`](/zh/guide/debugging) 或 [仪表盘](/zh/guide/dashboard)。

---

## Token 预算管理

在 `agent.yaml` 中限制单个智能体的用量：

```yaml
max_tokens: 50000
max_cost: 0.50      # 美元
```

进程达到上限时会被挂起，已有的工作不会丢失。工作流中的预算以及如何继续，见 [Token 经济](/zh/guide/token-economy)。

---

## Supervisor 树

Supervisor 随 daemon 启动一组后台智能体，并在它们结束时重新启动，与 Erlang/OTP 类似。

### 重启策略

| 策略 | 某个子进程结束时 |
|------|------------------|
| `one_for_one`（默认） | 只重启该子进程 |
| `one_for_all` | 停止所有子进程并全部重启 |
| `rest_for_one` | 重启该子进程以及列在它之后的子进程 |

### 配置

Supervisor 在全局的 `~/.config/rnix/init.yaml` 中定义，daemon 启动时读取；`rnix init` 会创建模板。项目中的 `init.yaml` 不会被使用。

```yaml
supervisors:
  - name: workers
    strategy: one_for_one
    max_restarts: 5
    max_window: 60s
    required: false
    children:
      - name: log-watcher
        intent: "Watch the build log and report new errors"
        agent: code-analyst
        restart: permanent
      - name: daily-report
        intent: "Summarize today's changes"
        provider: deepseek
        model: deepseek-flash
        restart: transient
```

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `strategy` | `one_for_one` | 见上文 |
| `max_restarts` | `3` | `max_window` 内允许的重启次数 |
| `max_window` | `60s` | 统计重启次数的时间窗口 |
| `required` | `false` | 为 `true` 时，该 Supervisor 启动失败则 daemon 不启动 |
| `children[].restart` | `permanent` | 见下表 |

| `restart` | 何时重启 |
|-----------|----------|
| `permanent` | 总是 |
| `transient` | 仅在失败后（退出码非零） |
| `temporary` | 从不 |

子进程完成任务后就会结束，因此 `permanent` 子进程每次都会重新开始任务。只需执行一次的任务请使用 `transient`。

### Supervisor 行为

- 第一次重启立即进行，之后等待时间从 1 秒逐渐增加，最多 30 秒。
- `max_window` 内的重启超过 `max_restarts` 次时，Supervisor 放弃重启并结束所有子进程。
- 你自己暂停子进程不会触发重启。恢复后，Supervisor 继续监视它。
- 在 `rnix strace` 中，Supervisor 显示 `SupervisorStartChild`、`SupervisorChildExit`、`SupervisorRestart` 和 `SupervisorShutdown` 事件。

---

## 相关文档

- [Dashboard](/zh/guide/dashboard) — 带停顿显示的可视化监控
- [进程恢复](/zh/guide/process-resume) — 暂停/恢复与进程恢复
- [调试](/zh/guide/debugging) — strace 和 gdb 深度检查
- [配置](/zh/guide/configuration) — init.yaml 的全部字段
- [安全](/zh/guide/security) — 免疫系统异常检测
