# 分布式追踪

多个智能体协作时，追踪可以显示谁启动了谁、各自用了多久，以及时间和 token 花在哪里。

---

## Trace ID 与 Span

每个从外部启动的进程都会获得一个 **Trace ID**，它的所有子进程共用这个 ID。一次 [compose](/zh/guide/compose) 运行的所有智能体属于同一个追踪。

每个进程是追踪中的一个 **Span**。进程结束时保存以下信息：

| 字段 | 说明 |
|------|------|
| `trace_id` | 追踪的 ID（32 位十六进制字符） |
| `span_id` / `parent_span_id` | 当前 Span，以及启动它的 Span |
| `pid`、`name` | 进程及其智能体名称 |
| `start_time_ms`、`end_time_ms`、`duration_ms` | 运行的起止时间和时长 |
| `syscall_count`、`tokens_used` | 工作量 |
| `status` | `ok`、`error` 或 `timeout` |

---

## 查看追踪

不带参数时，`rnix trace` 列出所有追踪：

```
$ rnix trace
TRACE ID                            SPANS    DURATION  ROOT
──────────────────────────────────────────────────────────────────────
4f1c2a9be07d4c5f8a3b6d2e91c07f54        3      10.50s  review-lead
```

带上 Trace ID，显示该追踪的 Span：

```
$ rnix trace 4f1c2a9be07d4c5f8a3b6d2e91c07f54
Trace: 4f1c2a9be07d4c5f8a3b6d2e91c07f54  |  3 spans  |  10.50s  |  3520 tokens

┌─ review-lead (PID 4)                   10.50s  1450 tok  ok
├─ doc-gen (PID 6)                        4.20s  1180 tok  ok
└─ checker (PID 7)                        4.50s  890 tok  ok
```

`--verbose` 额外显示 Span ID、syscall 数和开始时间，`--json` 输出供脚本使用的数据。

追踪从磁盘读取（数据目录下的 `traces/<trace-id>/spans.jsonl`），不需要 daemon。在 [仪表盘](/zh/guide/dashboard#追踪面板) 中按 `7` 也可浏览。

---

## 瓶颈分析

`rnix trace blame` 显示一次缓慢或昂贵的运行把时间和 token 花在了哪里：

```
$ rnix trace blame 4f1c2a9be07d4c5f8a3b6d2e91c07f54
Blame: 4f1c2a9be07d4c5f8a3b6d2e91c07f54  |  3 spans

── Critical Path (60.0% of total) ──────────────────────
→ review-lead (PID 4)                     10.50s   1450 tok
→ checker (PID 7)                         4.50s   890 tok
  Total: 6.30s / 10.50s

── Duration Hotspots ───────────────────────────────────
#1  review-lead (PID 4)               10.50s   100.0%
#2  checker (PID 7)                   4.50s   42.9%
#3  doc-gen (PID 6)                   4.20s   40.0%

── Token Hotspots ──────────────────────────────────────
#1  review-lead (PID 4)               1450 tok   41.2%
#2  doc-gen (PID 6)                   1180 tok   33.5%
#3  checker (PID 7)                   890 tok   25.3%
```

- **Critical Path（关键路径）** — 决定总时长的进程链。`Total` 只计算这条路径上的实际工作时间，不包含父进程单纯等待子进程的时间。加快路径之外的部分不会让整体更快。
- **Duration Hotspots** 和 **Token Hotspots** — 耗时最长和用掉最多 token 的 Span。
- **Error Chains（错误链）** — 有 Span 失败时出现，沿失败一直追到标有 `[ROOT CAUSE]` 的进程。

---

## 上下文内存分析器

以下两个命令查看单个进程的内部，需要 daemon。进程必须正在运行，或已结束但尚未被回收。

`rnix ctx-profile` 显示上下文由什么占用：

```
$ rnix ctx-profile 5
Ctx Profile: PID 5  |  CtxID 2  |  ~4039 tok / 8192 budget

── Classification ─────────────────────────────────────
Active              1777 tok   44.0%   5 msgs   ← referenced by current reasoning
Warm                 951 tok   23.5%   6 msgs   ← recently used
Cold                1311 tok   32.5%   9 msgs   ← not referenced
Leaked                 0 tok    0.0%   0 msgs   ← stale, not released

── Top Consumers ──────────────────────────────────────
#1  tool:read             2331 tok   57.7%
#2  system_prompt         1143 tok   28.3%
#3  assistant              522 tok   12.9%
#4  user                    43 tok    1.1%

── Suggestions ────────────────────────────────────────
• System prompt uses >25% of context; consider trimming
• Tool results dominate context; consider more concise tool outputs
```

**Leaked** 统计不再使用但仍占用空间的大块旧工具结果。

`rnix ctx-growth` 显示上下文如何逐步增长，并估算占满之前还剩多少步：

```
$ rnix ctx-growth 1
Context Growth: PID 1  |  4567/8192 tok  |  55.7% used
...
```

剩余不足 20% 时，输出中的告警变为 `WARNING`，不足 10% 时变为 `CRITICAL`。两个命令都支持 `--json`。

---

## 相关文档

- [调试](/zh/guide/debugging) — strace 和 gdb 交互式调试
- [时间旅行调试](/zh/guide/time-travel) — 录制与回放
- [可视化仪表盘](/zh/guide/dashboard) — 交互式浏览追踪
- [Token 经济](/zh/guide/token-economy) — 预算管理
