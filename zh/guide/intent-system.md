# 意图系统

你只需说明**要什么**。LLM 把目标拆成有依赖关系的子任务，Rnix 负责执行、重试失败的任务并跟踪进度。

---

## 快速开始

```bash
rnix apply "Switch the auth module to JWT"
```

这会启动 `orchestrator` 智能体，分三步进行：

1. **分解** — LLM 把目标拆成子任务。
2. **确认** — 在终端里，Rnix 列出子任务并等你回答。
3. **执行** — 依赖的子任务一完成，下一个就在自己的进程里运行。

```mermaid
graph LR
    design --> implement
    implement --> test
    implement --> docs
```

| 参数 | 说明 |
|------|------|
| `-y`、`--yes` | 不询问，直接开始 |
| `--json` | JSON 输出，同样不询问 |
| `-u`、`--update <id>` | 给已有的意图追加需求 |
| `--model`、`--provider` | orchestrator 使用的模型和 provider |

### 确认

问题由 Rnix 自己提出，智能体无法跳过。5 分钟内没有回答就算没有批准：什么都不执行，命令以失败结束。

不在终端里运行时（例如 CI），子任务直接执行。

---

## 状态

| 意图的状态 | 含义 |
|------------|------|
| `decomposing` | LLM 正在规划子任务 |
| `await_confirm` | 等待确认 |
| `executing` | 子任务正在运行 |
| `completed` | 所有子任务都成功 |
| `failed` | 至少一个子任务最终失败，`rnix apply` 也会以失败结束 |
| `interrupted` | 因暂停、被杀或 daemon 停止而中断，可以[继续](#中断后继续) |

子任务的状态有 `pending`、`executing`、`retrying`、`completed` 和 `failed`。

---

## 查看进度

```bash
rnix intent list                 # 所有意图，包括 daemon 重启之前的
rnix intent status               # 进行中的意图
rnix intent status intent-1      # 某个意图的详情
```

```bash
$ rnix intent status intent-1

Intent: intent-1
Root: "Switch the auth module to JWT"
State: executing
Progress: 2/4 (50%)

Nodes:
  [▶ executing] docs         - Update the login documentation  PID: 14
  [▶ executing] test         - Write tests for the JWT login  PID: 13
  [✓ completed] design       - Design the JWT login  PID: 11
  [✓ completed] implement    - Implement the JWT login  PID: 12
...
```

`rnix intent list --json` 里的子任务结果最多显示 500 个字符，完整内容用 `rnix intent status <id> --json` 查看。

---

## 追加需求

```bash
rnix apply "Also support refresh tokens" --update intent-1
```

LLM 会把新需求合并到现有的子任务里。已完成且没有变化的子任务不会重跑。如果改到了正在运行的子任务，会先结束旧进程再启动新的。更新无法应用时，意图保持原样。

---

## 失败与上限

- 子任务失败后会重试，默认总共最多尝试三次。
- 达到时间、步数或 token 上限，或上下文已满的子任务直接失败，**不再**重试，因为重来也是同样的结果。
- 子任务最终失败时，依赖它的子任务也算失败，无关的照常运行。

```yaml
# ~/.config/rnix/config.yaml
intent:
  timeout: 30m          # 每个子任务
  max_steps: 90         # 每个子任务
  max_tokens: 1500000   # 每个子任务，0 = 不限
  max_attempts: 3       # 总尝试次数
  history_max: 200      # 保留多少个已结束的意图，0 = 全部
```

---

## 中断后继续

意图保存在磁盘上。中断不算失败，也不占用尝试次数。

| 发生了什么 | 怎样继续 |
|------------|----------|
| 你暂停了 orchestrator | `rnix resume <uuid>`，没完成的子任务接着运行 |
| daemon 正常停止 | `rnix apply` 会自己重新连接；否则用 `rnix intent resume <id>` |
| orchestrator 被杀，或 daemon 崩溃 | `rnix intent resume <id>`，没完成的子任务重新开始 |

已完成的子任务不会重跑。继续运行的子任务，时限重新计算。

---

## 相关文档

- [Compose 编排](/zh/guide/compose) — 自己定义工作流
- [AgentShell](/zh/guide/agentshell) — 用脚本编排
- [自主智能体](/zh/guide/autonomous-agents) — 统一推理循环
- [Token 经济](/zh/guide/token-economy) — 预算管理
