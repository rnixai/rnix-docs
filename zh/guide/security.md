# 安全与自愈

Rnix 限制智能体能访问的范围，监视智能体的异常行为，并能把失败的任务交给相似的智能体。

---

## 工具与设备限制

- Skill 的 `allowed-tools` 限制使用它的智能体可用的工具和设备。见 [Agent 与 Skill](/zh/guide/agents-and-skills)。
- `rnix --tools` 和 compose 文件中的 `tools` 字段可以进一步缩小单个智能体的工具范围。
- 子进程的权限不会超过父进程：它的限制始终与父进程的限制取交集。
- 为某个进程挂载的 MCP 服务器，其他进程不能使用。

被拒绝的调用会向智能体返回 `PERMISSION` 错误。

::: warning 适用范围
这些限制以及下面的文件、命令和网络规则，适用于 Rnix 自己的工具。CLI 提供商（`claude-cli`、`codex-cli`、`cursor-cli`、`qwen-cli`）运行的是外部 CLI 的工具，遵循该 CLI 自己的权限设置。
:::

---

## 文件访问

| 规则 | 适用工具 |
|------|----------|
| 不能读取凭据目录和文件，如 `~/.ssh`、`~/.gnupg`、`~/.aws`、`~/.azure`、`~/.kube`、`~/.config/gcloud`、`~/.config/gh`、`~/.netrc` 和 `~/.git-credentials` | `Read`、`Glob`、`Grep` |
| 不能读取 Rnix 全局配置，其中的 `skills/` 和 `agents/` 除外 | `Read`、`Glob`、`Grep` |
| 不能读取宿主机的 `/proc` | `Read`、`Glob`、`Grep` |
| 只能写入工作目录内的文件，写入前先解析符号链接 | `Write`、`Edit` |
| 不能写入 `.rnix/`（compose 文件除外）、`.git/hooks` 和 `.git/config` | `Write`、`Edit` |

这些规则只覆盖文件工具。`Bash` 执行的命令拥有运行 daemon 的用户的权限。

---

## Shell 命令

`Bash` 会拒绝可能误伤机器的命令，例如删除 `/` 或主目录、格式化或覆盖磁盘、关机、fork 炸弹，以及把下载内容直接交给 shell 执行。

这项检查用于防止误操作，不是安全边界。要限制智能体，就不要给它 `Bash`。

---

## 网络访问

`WebFetch` 不访问本机和内网地址。检查的是实际连接的地址，因此指向内网地址的公网域名同样会被拒绝。需要访问内网时，在全局 `~/.config/rnix/config.yaml` 中设置并重启 daemon：

```yaml
web:
  allow_private_network: true
```

即使开启，链路本地地址仍然禁止访问。项目自己的配置不能改变这项设置。

---

## API Key 与数据

- 智能体启动的程序（`Bash` 和 MCP 服务器）拿不到 Rnix 使用的 API key。MCP 服务器需要 key 时，在它的 `env` 中用 `${NAME}` 显式传入。
- 项目的 `providers.yaml` 不能把全局配置使用的 key 发往全局配置没有用过的地址。项目自己 `.env` 文件中的 key 不受限制。
- 进程数据保存在只有当前用户可读的文件中（`0600`，目录 `0700`）。

---

## Spawn 安全

智能体用 `Agent` 工具创建子进程时，有两条规则保障进程树的安全：

**限制会继承。** 子进程的设备和工具始终是父进程的子集，智能体无法靠启动助手来获取自己被拒绝的资源。

**深度有上限。** 每次 `Agent` 调用深入一层，最多到 `MaxSpawnDepth`（4）。超过后调用会被拒绝：

```
spawn rejected: maximum spawn depth 4 reached (current depth 4). Child processes inherit your device restrictions and cannot gain new permissions by spawning deeper. Use complete to report your results with the devices you have
```

**反复失败会停止进程。** 连续 3 次同类工具错误（超时为 8 次），或不同种类的错误累计 6 次后，进程会结束，避免不断失败的智能体一直运行。

---

## 免疫系统配置

免疫系统学习每个智能体的正常行为，并报告偏离正常行为的进程。它**默认启用，以 warn-only 模式运行**：只记录异常，进程继续运行。

要自动挂起异常进程，在全局配置中关闭 `warn_only` 并重启 daemon：

```yaml
# ~/.config/rnix/config.yaml
immune:
  enabled: true
  warn_only: false            # 发现异常时挂起
  deviation_threshold: 3.0
  min_samples: 5
```

### 配置字段

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | `bool` | `true` | 启用或禁用免疫系统 |
| `warn_only` | `bool` | `true` | 只记录异常，不挂起进程 |
| `deviation_threshold` | `float` | `3.0` | 高出均值多少个标准差视为异常 |
| `min_samples` | `int` | `5` | 开始检测前需要的成功运行次数（至少 2） |
| `reinforcement_threshold` | `int` | `5` | 协作路径达到多少次交互后标记为强化 |
| `min_migration_similarity` | `float` | `0.3` | 能力迁移的最小相似度（0–1） |
| `threat_ttl_days` | `int` | `30` | 启动时丢弃早于该天数的威胁签名；`0` = 永不过期 |
| `max_threats` | `int` | `500` | 每个项目的威胁签名保存上限（保留最新的）；`0` = 不设上限 |

### 运行模式

| 模式 | `enabled` | `warn_only` | 行为 |
|------|-----------|-------------|------|
| **观测模式**（默认） | `true` | `true` | 监控，记录异常和威胁签名，不挂起进程 |
| **执行模式** | `true` | `false` | 同时挂起异常进程及其后代（SIGPAUSE） |
| **禁用** | `false` | — | 不监控 |

免疫系统属于默认的 `full` [Feature Profile](/zh/guide/configuration)。`baseline`、`core` 和 `adaptive` 会关闭它。

---

## 免疫守护进程

### 行为基线

系统按项目、按 Agent 模板，根据以往成功的运行建立行为画像：

| 指标 | 用途 |
|------|------|
| 每次运行中各 syscall 的调用次数（均值、标准差、最大值） | 异常检测 |
| Token 速率和运行时长 | 显示在 `rnix immune status` 中 |

只统计进程自己发起的调用，如 `Open`、`Write` 和 `Spawn`。失败的运行不计入。没有指定 Agent 的进程不建立画像。

### 异常检测

进程运行时，它的调用次数会与画像比较。告警需要同时满足三个条件：

- 次数高于 `均值 + 3σ`（`deviation_threshold`）
- 次数高于 5
- 次数超过基线中出现过的最大值的 1.5 倍

告警之后，同一 syscall 的次数翻倍才会再次报告。

### 威胁记忆

每种新的异常会按项目保存为威胁签名。已知签名只会给告警**加标注**（`matches known threat <id>`），不会单独触发告警。

daemon 启动时会清理威胁记忆：去除重复项，并应用 `threat_ttl_days` 和 `max_threats`。

### 命令

```bash
$ rnix immune status
Immune Daemon: running (uptime: 2h15m)
Mode: warn-only
Security: 1 alerts
Profiles: 2
Active Monitors: 3
Threat Memory: 1 signatures

AGENT TEMPLATE       SAMPLES  TOKEN RATE (avg)  DURATION (avg)  LAST UPDATED  PROJECT
code-analyst              12        85.3 tok/s           42.1s  2026-03-10    my-app-1a2b3c4d
doc-writer                 8        60.7 tok/s            1.5m  2026-03-12    my-app-1a2b3c4d

ALERTS (1):
  PID 7: syscall_freq - Open count 40 exceeds baseline 8.0 by 5.0x (2026-03-13 10:42:07)
    Actions: rnix immune resume 7 | rnix kill 7
```

```bash
rnix immune resume <pid>                       # 恢复被挂起的进程并清除告警
rnix immune forget <template>                  # 删除一个 Agent 的签名
rnix immune forget <template> --metric <name>  # 删除一个 syscall 的签名
rnix immune forget --all                       # 删除全部签名
```

如果签名是从误报中学来的，用 `forget` 删除。

---

## 能力迁移

受监管的子进程超过 supervisor 的重启上限时，它的任务可以交给相似的智能体。此功能需要启用免疫系统。

1. Rnix 查找与失败智能体的相似度不低于 `min_migration_similarity` 的智能体
2. 候选者按相似度（60%）和[声誉](/zh/guide/token-economy)（40%）排序
3. 用相同的意图启动最合适的候选者。失败进程的对话不会转移

随后 supervisor 记录 `SupervisorMigration` 事件并继续运行。没有合适的智能体时，supervisor 停止其余子进程并退出。

### 相似度矩阵

相似度由 Skill 重叠度（70%）和协作频率（30%）组成。只比较曾带着 Skill 运行过的智能体：

```bash
$ rnix immune similarity code-analyst
Capability Similarity for "code-analyst":

AGENT                SIMILARITY       SKILL
security-scanner           0.65        0.50
doc-writer                 0.35        0.50
```

---

## 协作拓扑

Rnix 记录哪些智能体互相启动、哪些互相发送消息：

```bash
$ rnix topology
Collaboration Topology (3 agents, 2 edges)

NODES:
AGENT                REPUTATION  CONNECTIONS
code-analyst               0.82            2
doc-writer                 0.75            1
security-scanner           0.90            1

EDGES:
AGENT                AGENT                SPAWN  MSG  TOTAL  REINFORCED
code-analyst         security-scanner         6    1      7  *
code-analyst         doc-writer               2    0      2

REINFORCED PATHS (1):
  code-analyst <-> security-scanner (7 interactions)
```

边没有方向：每对智能体只列一次，按字母顺序排列。达到 `reinforcement_threshold` 次交互后，路径会标记为强化。拓扑用于观察，这些计数也会计入相似度矩阵。

---

## 相关文档

- [智能涌现](/zh/guide/emergence) — 这些机制如何协同工作
- [监控与 Supervisor](/zh/guide/monitoring) — 进程监控和重启策略
- [Token 经济](/zh/guide/token-economy) — 预算和声誉
- [自主智能体](/zh/guide/autonomous-agents) — 统一推理循环
- [Compose 编排](/zh/guide/compose) — 多智能体 DAG 工作流
