# 进程暂停、恢复与故障恢复

进程可以在执行中途暂停、跨 daemon 重启保留，并从磁盘继续运行。已经结束的进程也可以继续。

---

## 设计哲学

传统 Unix 将"死亡"视为终态——进程一旦退出就不复存在。Rnix 将 **Dead 视为冻结状态**：进程数据保留在磁盘上，直到垃圾回收清理。任何 Dead、Zombie 或 Suspended 状态的进程都可以用 `rnix resume` 继续。

**核心原则**：恢复是基于已保存的历史构建一个新的运行进程。它得到新的 PID，但 UUID 不变，因此应使用 UUID 来长期指代一个进程（`rnix ps -a --uuid`）。

---

## 进程状态

| 状态 | 含义 | 可恢复？ |
|------|------|---------|
| **Created** | 已分配，尚未启动 | — |
| **Running** | 推理循环执行中 | — |
| **Suspended** | 被用户或内核暂停 | 是 |
| **Zombie** | 已结束，资源尚未释放 | 是 |
| **Dead** | 已结束，资源已释放 | 是 |

进程数据保存在 `<数据目录>/projects/<project-id>/steps/<uuid>/`，`<数据目录>` 默认为 `~/.local/share/rnix`。不属于任何项目的进程使用 `<数据目录>/global/steps/<uuid>/`。

### 自动挂起

内核也会主动挂起进程，原因显示在 `suspend_reason` 中：

| 原因 | 触发条件 | 恢复方式 |
|------|---------|---------|
| `quota_exhausted` | 提供商额度窗口耗尽，或所需等待超过重试预算 | 提供商声明的窗口重置后自动恢复（`resume_at_ms`）；否则 `rnix resume` |
| `context_full` | 单步输入超过 `context_budget`，压缩后仍然超过 | `rnix resume`，继续前会先压缩上下文 |
| `loop_detected` | 同一动作与结果重复达到循环阈值的 2 倍 | `rnix resume`（可配合 `--new-input` 引导方向） |
| `budget_exhausted` | `max_tokens` 或 `max_cost` 用尽 | `rnix resume` |
| `daemon_shutdown` | 进程运行时 daemon 停止 | daemon 再次启动时自动恢复 |

由你暂停的进程，原因为 `user_suspended`（`rnix suspend`）或 `user_paused`（Dashboard 或 `SIGPAUSE`）。

Supervisor 不会重启被你暂停的子进程，也不会重启因 `quota_exhausted` 挂起的子进程，而是等它们继续。其他自动挂起按重启策略处理：先结束旧进程，再启动新的。

### 挂起与恢复

```bash
rnix suspend <pid>             # 暂停一个运行中的进程
rnix resume <pid|uuid>         # 继续运行
rnix resume --fork <pid|uuid>  # 以新进程、新 UUID 继续
```

挂起会取消正在进行的 LLM 调用，恢复后重做这一步。挂起期间耗时停止累计。

### 子树操作

`rnix suspend` 只影响单个进程。要连同后代一起暂停，在[仪表盘](/zh/guide/dashboard)中选中进程按 `p`，按 `r` 恢复。

```
PID 1 orchestrator (Running)
├── PID 2 coder (Running)
├── PID 3 reviewer (Running)
└── PID 4 researcher (Suspended)

# 在 PID 1 上按 p：PID 1、2、3 被挂起，PID 4 原本就处于挂起状态。
```

暂停和恢复只作用于所选进程及其后代，不会改变它的父进程。

---

## 恢复模式

| 模式 | 命令 | UUID | 使用场景 |
|------|------|------|----------|
| **接续** | `rnix resume <pid\|uuid>` | 保持不变 | 暂停、退出或 daemon 崩溃后继续 |
| **分叉** | `rnix resume --fork <pid\|uuid>` | 新 UUID + `origin_uuid` | Git 式探索 |
| **截断分叉** | `rnix resume --fork --from-step N <pid\|uuid>` | 新 UUID | 从历史中途重试 |
| **引导恢复** | `rnix resume --new-input <text> <pid\|uuid>` | 保持不变（配 `--fork` 则为新 UUID） | 带新输入继续 |
| **Compose 节点** | `rnix compose resume --node <name>` | 复用上述模式 | DAG 节点恢复 |

### 接续模式

```bash
$ rnix resume <uuid>
Process resumed: PID 5 (UUID <uuid>), continuing from step 11
```

恢复以下内容：

| 内容 | 来源 |
|------|------|
| 系统提示词 | `process-meta.json`，保持不变 |
| 对话 | `checkpoint.json` 和 `steps.jsonl` 中较新的一份 |
| 提供商、模型、工具限制、MCP 服务器、token 计数、启动设置 | `proc-info.json` |

- 正在等待子进程的进程，恢复后继续等同一个子进程；子进程已结束则直接使用它的结果。
- 其他被打断的工具调用会告知 LLM 已中断，由它确认当前状态。
- 正在执行意图的进程继续执行同一个意图；崩溃之后使用 `rnix intent resume <intent-id>`。见[意图系统](/zh/guide/intent-system)。

### 分叉模式

创建一个新进程，带有新 UUID 和指向原进程的 `origin_uuid`。原进程的数据不会改变：

```bash
$ rnix resume --fork <uuid>
Process forked: PID 6 (UUID <new-uuid>), continuing from step 11
```

Dashboard 进程详情中的 Lineage 部分显示来源进程和分叉。分叉出的进程不会接管原进程的子进程和意图。

### 截断分叉

从指定步骤重新开始，例如用来纠正错误：

```bash
rnix resume --fork --from-step 5 <uuid>
# 恢复到第 5 步为止的历史，然后从第 6 步继续
```

> **注意**：`--from-step` 要和 `--fork` 一起使用。不带 `--fork` 时，如果进程已有检查点，回退到之前的步骤会被拒绝。

### 引导恢复（`--new-input`）

在恢复的对话之后追加一条新的用户消息，在保留上下文的同时改变方向：

```bash
rnix resume --new-input "现在只聚焦 auth 模块" <uuid>
```

配合 `--fork` 可以在不改变原运行的前提下尝试新方向：

```bash
rnix resume --fork --new-input "换个思路试试" <uuid>
```

### CLI 提供商

`claude-cli`、`codex-cli`、`cursor-cli` 和 `qwen-cli` 的对话保存在外部 CLI 中。Rnix 记录会话 ID，恢复时让 CLI 继续同一个会话。

无法继续时，Rnix 会打印警告、记录 `ResumeWarning` 事件，并**从原始任务重新开始，已做过的步骤可能重复执行**。以下情况会这样：

- 中断之前 CLI 还没有任何输出；
- CLI 中已经没有这个会话；
- 换了提供商，或曾由 fallback 提供商完成过调用；
- 使用了 `--from-step`；
- 对 `cursor-cli` 或 `qwen-cli` 使用了 `--fork`。

### 脚本与 Supervisor

- 已暂停的脚本（`rnix run`）或 supervisor 用 `rnix resume` 从原处继续，PID 不变。不支持 `--fork`、`--from-step` 和 `--new-input`。
- daemon 停止后脚本无法继续，需要重新运行；脚本启动的智能体可以单独恢复。
- daemon 停止时 supervisor 树会结束，下次启动时按 `init.yaml` 重新创建。

---

## 检查点系统

检查点在进程运行期间保存对话，避免长任务在崩溃后从零开始：

- **频率**：每 5 个推理步骤或每 30 秒，以先到者为准；进程挂起和 daemon 停止时也会写入
- **失败语义**：检查点写入失败不会中断进程
- **检查点损坏**：改用 `steps.jsonl` 重建历史

可在 `~/.config/rnix/config.yaml` 中调整频率：

```yaml
checkpoint:
  interval_steps: 5
  interval_seconds: 30
```

进程的文件：

```
<数据目录>/projects/<project-id>/steps/<uuid>/
├── steps.jsonl          # 推理步骤
├── events.jsonl         # Syscall 事件
├── raw.jsonl            # 原始 LLM 请求与响应
├── ctx-profile.json     # 上下文热力图快照
├── process-meta.json    # 系统提示词 + 工具定义
├── proc-info.json       # 进程元数据与启动设置
└── checkpoint.json      # 最新的检查点
```

---

## Daemon 重启持久化

- **关闭时**：运行中的进程以 `daemon_shutdown` 为原因挂起并保存。
- **启动时**：从磁盘载入已挂起的进程，它们以新的 PID 重新出现在 `rnix ps` 中。因 daemon 停止而挂起的自动继续；因其他原因挂起的保持原状，直到你恢复它们或额度窗口重置。
- **崩溃之后**：当时正在运行的进程不会自动继续，用 UUID 恢复即可，最多丢失正在进行的那一步。

重启后不会重复使用以前进程的 PID。

---

## 垃圾回收

在 `~/.config/rnix/config.yaml` 中配置清理：

```yaml
gc:
  retention_days: 30        # 示例。删除结束超过 N 天的进程；默认 0 = 关闭
  max_entries: 500          # 示例。每个项目最多保留 N 个已结束的进程；默认 0 = 关闭
  interval_seconds: 3600    # 后台扫描间隔（最小 60，默认 1 小时）
  raw_retention_days: 30    # 删除 N 天未写入的 raw.jsonl；默认 30，0 = 关闭
  raw_max_total_mb: 10240   # raw.jsonl 的总大小上限，从最旧的删起；默认 10240，0 = 关闭
  compress_after_days: 1    # N 天后压缩已结束进程的记录；默认 1，0 = 关闭
```

::: warning 默认值
`retention_days` 和 `max_entries` 默认都为 `0`：进程数据永久保留。默认只清理 `raw.jsonl`，恢复进程不需要它。
:::

### GC 规则

- 超过 `retention_days` 或 `max_entries` 任一限制的进程会被清理
- **Running 和 Suspended 进程永远不会被清理**
- `proc-info.json` 损坏或没有结束时间的进程会跳过
- 压缩把 `steps.jsonl`、`events.jsonl` 和 `raw.jsonl` 变为 `.zst` 文件（小于 64 KB 的不处理），rnix 命令照常读取

### CLI

```bash
rnix gc --dry-run          # 预览候选条目（表格）
rnix gc --dry-run --json   # 预览候选条目（JSON，适合脚本）
rnix gc                    # 执行清理；超过 100 条时提示 [y/N]
rnix gc --force            # 跳过确认
rnix gc --json             # JSON 输出（隐含 --force）
```

---

## 命令

| 命令 | 说明 |
|------|------|
| `rnix suspend <pid>` | 挂起进程 |
| `rnix resume <pid\|uuid>` | 继续运行进程 |
| `rnix resume --fork <pid\|uuid>` | 以新进程、新 UUID 继续 |
| `rnix resume --fork --from-step N <pid\|uuid>` | 从第 N 步分叉 |
| `rnix resume --new-input <text> <pid\|uuid>` | 带一条新的用户消息继续 |
| `rnix compose resume --node <name>` | 恢复 Compose DAG 节点 |
| `rnix intent resume <intent-id>` | 继续被中断的意图 |
| `rnix ps -a --uuid` | 列出所有进程（含已结束的）及其 UUID |
| `rnix gc` | 清理旧进程数据 |

---

## 相关文档

- [核心概念](/zh/guide/concepts) — 进程生命周期和状态机
- [仪表盘](/zh/guide/dashboard) — 带暂停/恢复功能的可视化进程管理
- [配置](/zh/guide/configuration) — GC 设置
- [监控](/zh/guide/monitoring) — 心跳监控器和 supervisor 树
