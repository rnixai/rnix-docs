# 时间旅行调试

录制智能体的行为，在录制中前后移动，并可从任意位置在新进程中继续运行。

---

## 概览

- **录制** — 保存运行中进程的 syscall、LLM 响应和状态变化
- **回放** — 在事件中前后移动，不会重新执行任何操作，也不消耗 token
- **分叉** — 从较早的步骤在新进程中继续，还可以追加一条指令

即使没有录制，也可以逐步查看进程的推理步骤：Rnix 会为每个进程保存这些步骤。

---

## 录制

```bash
$ rnix record start 1
Recording started for PID 1 (record-id: 1-1709856000)

$ rnix record stop 1
Recording stopped for PID 1 (42 events captured)

$ rnix record list
```

进程结束时，录制也会结束。还可以在 [仪表盘](/zh/guide/dashboard) 中按 `R`，或在 [gdb](/zh/guide/debugging) 中用 `record start` 和 `record stop` 控制录制。

`rnix record list` 列出所有录制，并在 **Step Sessions** 下列出可以回放推理步骤的进程。

### 存储

录制保存在数据目录中（默认 `~/.local/share/rnix`）：

```
records/<record-id>/
├── metadata.json    # 进程、意图、时间、事件数、状态
└── events.jsonl     # 录制的事件，每行一个
```

录制包含 syscall 的参数、结果和耗时，但对 LLM 响应只记录模型和 token 数。要查看完整的请求和响应，使用 [`rnix strace <pid> --raw`](/zh/guide/debugging#raw-llm-io)。

---

## 回放

```
$ rnix replay 1-1709856000
[replay] Loading record 1-1709856000...
[replay] PID: 1 | Intent: "Analyze code quality" | Events: 42 | Status: completed
[replay] Duration: 12s
[replay] Type 'help' for commands, 'quit' to exit

replay> next
[#001 +0.0s] syscall: Open("/dev/llm/claude") → 3 (1ms)
[1/42]
```

| 命令 | 说明 |
|------|------|
| `next` / `n` | 前进一个事件 |
| `prev` / `p` | 后退一个事件 |
| `goto <seq>` | 跳转到某个事件 |
| `list` / `l` | 显示当前位置附近的事件 |
| `info` / `i` | 录制的摘要 |
| `fork` | 从这里在新进程中继续 |
| `quit` / `q` | 退出 |

回放不需要 daemon。`--verbose` 显示全部参数，`--json` 输出 JSON。仍在录制的进程暂时不能回放。要在仪表盘中播放，使用 `rnix dashboard --load <record-id>`。

### 回放推理步骤

用进程的 UUID（或其开头部分）代替 record ID，可以逐步查看推理步骤：

```bash
rnix replay <uuid>
```

命令相同，每次显示一个步骤的动作、工具、token 和耗时。

---

## 分叉继续

`fork` 启动一个新进程，从当前位置之前最后完成的步骤继续。原进程不受影响。需要 daemon 正在运行。

```
replay> goto 30
...
replay> fork
[fork] Original: PID 1 (UUID ...)
[fork] Intent: "Analyze code quality"
[fork] Continues after step 5
...
fork> append 这次重点检查错误处理
fork> continue
[fork] New process: PID 12 (UUID ...), continuing from step 5
[fork] Use 'rnix ps' to check status, 'rnix strace 12' to trace.
```

| 命令 | 说明 |
|------|------|
| `append <msg>` | 为新进程追加一条用户消息 |
| `show` | 显示将要分叉的内容 |
| `continue` / `go` | 启动新进程 |
| `cancel` | 返回回放 |

不进入回放时，`rnix resume --fork <uuid> --from-step <n>` 效果相同，见 [进程恢复](/zh/guide/process-resume#截断分叉)。

---

## 使用场景

- **找出运行在哪里出错** — 跳到最后一个事件，用 `prev` 逐个后退，直到第一个错误决策。
- **尝试另一个方向** — 在该决策之前分叉，追加一条提示，再比较两次结果。
- **节省 token** — 只重做长任务的末尾，而不是从头开始。

---

## 相关文档

- [调试（strace 与 gdb）](/zh/guide/debugging) — 实时调试
- [分布式追踪](/zh/guide/distributed-tracing) — 跨进程追踪分析
- [可视化仪表盘](/zh/guide/dashboard) — 播放录制
