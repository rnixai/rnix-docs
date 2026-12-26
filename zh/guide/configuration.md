# 配置指南

Rnix 使用分层配置系统，通过 YAML 配置文件、Agent 定义和 Skill 定义来控制行为。运行 `rnix init` 可初始化配置环境。

---

## 配置模型

Rnix 的配置有三个独立维度：

### 1. 配置文件分层（XDG 风格）

配置文件存放在两个位置：

| 层级 | 位置 | 用途 |
|------|------|------|
| **全局层** | `~/.config/rnix/`（或 `$XDG_CONFIG_HOME/rnix/`） | 用户级设置 |
| **项目层** | `<project>/.rnix/` | 项目级设置 |

每个文件组合两层的方式不同：

| 文件 | 全局 | 项目 | 组合方式 |
|------|------|------|----------|
| `providers.yaml` | 有 | 有 | 按提供商 `name` 合并，项目字段优先 |
| `mcp.yaml` | 有 | 有 | 按服务器名合并，项目中的同名服务器取代全局的 |
| `web-search.yaml` | 有 | 有 | 项目文件取代全局文件 |
| `config.yaml` | 有 | 无 | 只读取全局目录 |
| `init.yaml` | 有 | 无 | 只读取全局目录 |
| `compose.yaml` | 无 | 有 | 仅项目 |

项目目录的确定方式：从当前目录向上查找，直到找到 `.rnix/` 目录。

### 2. Skill 存储（agentskills.io 2×2 模型）

Skill 遵循 [agentskills.io](https://agentskills.io/) 规范的 dual-scope × dual-namespace 模型。Rnix 在每个 scope 下实现了**两个 namespace**：

| | Native Namespace（Rnix） | Agents Namespace（agentskills.io） |
|---|---|---|
| **Project scope** | `<project>/.rnix/skills/` | `<project>/.agents/skills/` |
| **User scope** | `~/.config/rnix/skills/` | `~/.agents/skills/` |

- **Native namespace**（`.rnix/skills/`、`~/.config/rnix/skills/`）：Rnix 专属 skill，同 scope 内优先级最高
- **Agents namespace**（`.agents/skills/`、`~/.agents/skills/`）：遵循 agentskills.io 跨工具标准——置于此处的 skill 对 Cursor、OpenCode、Windsurf 等兼容工具可见

优先级：`project/native > project/agents > user/native > user/agents`。详见 [Skill 包管理](/zh/guide/skill-packages)。

### 3. 数据目录（会话与历史）

运行数据——推理步骤、检查点、事件、可恢复历史——**不**存放在配置旁边，而是位于单一的全局**数据目录**，按以下顺序解析：

| 优先级 | 来源 | 解析路径 |
|--------|------|----------|
| 1 | `RNIX_DATA_DIR` | 取其原值 |
| 2 | `XDG_DATA_HOME` | `$XDG_DATA_HOME/rnix` |
| 3 | （默认） | `~/.local/share/rnix` |

在数据目录下，每个项目在**项目注册表**中拥有自己的子树，以一个确定性的、可读的 ID 作为键：

```
<data-dir>/
├── global/                      ← 不属于任何项目的进程
└── projects/
    ├── my-api-3f9a1c2b/         ← <sanitized-basename>-<hash8>
    │   └── steps/
    │       └── <uuid>/          ← events.jsonl、proc-info.json、检查点
    └── another-repo-7c4e0d11/
        └── steps/
```

ID 形如 `<sanitized-basename>-<hash8>`，其中 `hash8` 是 `sha256(项目绝对路径)` 的前 4 字节。哈希可避免两个同名 basename 的项目（例如两个不同的 `api/` 目录）相互冲突，basename 则保持目录可读。如此集中存储，使得 `rnix ps -a`、`rnix record`、`rnix replay`、`rnix resume` 能从单一根目录**跨所有项目**枚举历史，也让[垃圾回收](#垃圾回收-gc)能全局地应用 `retention_days` / `max_entries`。

### 目录结构

```
~/.config/rnix/                  ← 全局配置
├── providers.yaml               ← 由 rnix init 创建
├── config.yaml                  ← 由 rnix init 创建（只有注释）
├── init.yaml                    ← 由 rnix init 创建（无服务）
├── mcp.yaml                     ← 可选；rnix init --with-mcp-examples
├── web-search.yaml              ← 可选
├── agents/                      ← 全局 Agent 定义
│   └── code-analyst/
│       ├── agent.yaml
│       └── instructions.md
└── skills/                      ← 用户 skill（native namespace）
    └── code-analysis/
        └── SKILL.md

~/.agents/skills/                ← 用户 skill（agents namespace，agentskills.io 标准）
└── web-research/                ←   与 Cursor、OpenCode 等共享
    └── SKILL.md

<project>/.rnix/                 ← 项目配置
├── providers.yaml               ← 可选
├── mcp.yaml                     ← 可选
├── web-search.yaml              ← 可选
├── compose.yaml                 ← 可选
├── agents/                      ← 项目 Agent 定义
├── skills/                      ← 项目 skill（native namespace）
└── state/                       ← 运行时状态

<project>/.agents/skills/        ← 项目 skill（agents namespace，agentskills.io 标准）
└── shared-util/                 ←   项目内跨工具共享
    └── SKILL.md
```

> **注意**：`~/.agents/skills/` 和 `.agents/skills/` **不**由 `rnix init` 创建，而是在首次使用（`rnix skill install --shared`）时创建。这遵循 agentskills.io 约定——`.agents/` 目录属于生态，不属于单一工具。

### 合并规则

- **`providers.yaml`**：深度合并。提供商按 `name` 对应，因此项目可以只改全局提供商的某个字段，也可以新增提供商。提供商内部的列表整体替换。
- **`mcp.yaml`**：按服务器名合并。
- **`web-search.yaml`**：不合并，项目文件取代全局文件。
- **Agent**（`agents/`）：项目与全局有同名 agent 时，两份 `agent.yaml` 深度合并，项目字段优先（列表整体替换）。`instructions.md` 优先取项目的，没有则取全局的。
- **Skill**（`skills/`）：不合并。优先级最高的副本（`project/native > project/agents > user/native > user/agents`）取代其他副本。

> **`config.yaml` 和 `init.yaml` 只有全局层**：daemon 是单一的每用户进程，因此这两个文件**只**在 daemon 启动时从 `~/.config/rnix/` 读取。放在 `.rnix/` 下的同名文件不起作用。

### 初始化

```bash
# 同时创建全局（~/.config/rnix/）和项目（.rnix/）目录
rnix init

# 另外在全局目录写入带 Playwright 服务器的示例 mcp.yaml
rnix init --with-mcp-examples
```

`rnix init` 是幂等的，已存在的内容会被跳过。全局目录中还会写入内置的 agent 和 skill。项目中会创建 `agents/`、`skills/`、`data/`、`state/` 和一个只有注释的 `config.yaml`；`providers.yaml` 等其他文件需要时自行添加。

`--with-mcp-examples` 不会覆盖已有的 `mcp.yaml`。详见 [MCP 集成](/zh/guide/mcp-integration#rnix-init-with-mcp-examples)。

---

## config.yaml — 全局配置

位于 `~/.config/rnix/config.yaml`，对所有项目生效，在 daemon 启动时读取。修改后运行 `rnix daemon stop`，下一条命令会以新设置启动 daemon。

### 特性档案（Feature Profile） {#特性档案-feature-profile-}

特性档案控制运行时激活哪些涌现子系统。它们支持**消融实验**——选择性禁用能力，以衡量每一层对整体智能涌现的贡献。

提供四个命名预设和一个 `custom` 模式，用于精细控制：

| 档案 | 描述 |
|------|------|
| `baseline` | 仅基础设施——裸 LLM + VFS 设备。无规划、无子进程、无自适应机制。 |
| `core` | 基础设施 + 核心机制——规划、子进程派生、上下文压缩。 |
| `adaptive` | 核心 + 反馈闭环——运行时学习、技能获取、路径重规划。 |
| `full` | 所有能力启用，包括免疫系统。**默认值。** |
| `custom` | 逐项控制——未显式列出的 flag 默认为 `true`。 |

**配置方式：**

```yaml
# ~/.config/rnix/config.yaml
features:
  profile: full   # baseline | core | adaptive | full | custom
  custom:         # 仅 profile=custom 时生效
    planning: true
    replan: false
    specialize: true
    discover_skill: true
    spawn: true
    diff_memory: false
    stem_matcher: false
    immune: true
    compaction: true
```

**预设矩阵：**

| 特性 | baseline | core | adaptive | full（默认） |
|------|----------|------|----------|--------------|
| `planning` | false | true | true | true |
| `replan` | false | false | true | true |
| `specialize` | false | false | true | true |
| `discover_skill` | false | false | true | true |
| `spawn` | false | true | true | true |
| `diff_memory` | false | false | true | true |
| `stem_matcher` | false | false | true | true |
| `immune` | false | false | false | true |
| `compaction` | false | true | true | true |

**环境变量覆盖：**

设置 `RNIX_FEATURE_PROFILE` 可覆盖配置文件中的设定。有效值：`baseline`、`core`、`adaptive`、`full`、`custom`。无效值会产生警告并回退到 `full`。

```bash
RNIX_FEATURE_PROFILE=baseline rnix -i "analyze this code"
```

::: warning daemon 启动时读取一次
`RNIX_FEATURE_PROFILE` 只在 daemon 进程启动时经其自身环境读取**一次**。在 shell 里 export 它对**已在运行的 daemon 无效**——CLI 检测到不匹配会向 stderr 打印警告。要更改活跃 daemon 的档案，需运行 `rnix daemon stop`，让下一条命令重启 daemon（CLI 自启动的 daemon 会继承该变量并生效）。
:::

**Custom 模式：**

当 `profile: custom` 时，仅应用 `custom:` 下显式列出的 flag。未列出的 flag 默认为 `true`——custom 模式用于精准消融，而非全面禁用。

**查看当前活跃档案：**

使用 `rnix config show` 显示活跃的特性档案和各项 flag。详见 [CLI 参考](/zh/reference/cli#rnix-config)。

参见[特性档案与消融](/zh/guide/emergence#特性档案与消融)了解档案如何映射到涌现堆栈。

### 垃圾回收（GC）

daemon 在后台清理并压缩进程数据。默认设置下，进程历史永久保留，只删除旧的原始请求记录。

```yaml
gc:
  retention_days: 0         # 删除 N 天前结束的进程
  max_entries: 0            # 历史中最多保留 N 个进程
  interval_seconds: 3600    # 扫描周期（最小 60）
  raw_retention_days: 30    # 删除 N 天未写入的 raw.jsonl
  raw_max_total_mb: 10240   # 合计超出时从最旧的 raw.jsonl 删起
  compress_after_days: 1    # 压缩 N 天未写入的记录
```

以上为默认值。除 `interval_seconds` 外，设为 `0` 表示关闭该规则。

- `retention_days` 和 `max_entries` 取并集——命中任一即可被删除
- Running 和 Suspended 进程永远不会被删除
- 删除 `raw.jsonl` 不影响恢复进程
- 压缩会把已结束进程的 `steps.jsonl`、`events.jsonl` 和 `raw.jsonl` 变成 `.zst` 文件。Rnix 的命令照常读取，恢复进程时会自动还原

```bash
rnix gc --dry-run          # 预览候选
rnix gc                    # 执行清理；超过 100 条时要求确认
rnix gc --force            # 跳过确认
rnix gc --json             # JSON 输出（隐含 --force）
```

详见 [进程恢复](/zh/guide/process-resume#垃圾回收)。

### 原始请求记录（Raw Capture） {#raw-capture}

Rnix 会记录每次 LLM 调用的原始请求与响应——API 驱动记 HTTP body，CLI 驱动记完整命令调用及输出——以便核实究竟发送了什么（prompt、`reasoning_effort`、temperature……）。该功能**默认开启**。

```yaml
raw_capture:
  enabled: true              # 默认 true；设 false 则关闭原始记录
  max_output_bytes: 4194304  # 单条记录的大小上限（默认 4 MB）
```

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `enabled` | `true` | 总开关；`false` 则所有进程不再写 `raw.jsonl` |
| `max_output_bytes` | `4194304`（4 MB） | 单条记录的大小上限。超出时从最长的文本字段开始替换为 `<truncated: …>` 标记，直到不超限，并标记 `truncated: true` |

行为：

- 每次 LLM 调用会向 `<data-dir>/.../steps/<uuid>/raw.jsonl` 追加一行 NDJSON，与 `steps.jsonl` / `events.jsonl` 同目录。文件采用 lazy 创建——某驱动从未产生 capture 时不会留下空文件。
- **失败调用同样会被记录**，带 `outcome: "error"` 及错误文本，因此失败的那次请求仍可取回。
- 写盘前**凭据自动脱敏**——授权与 API key 请求头，以及匹配的命令行参数 会被替换为不可逆的 `redacted(len=…,prefix=…,sha256=…)` 指纹；reasoning-effort 与 model 等 flag 保留真实值。
- `raw.jsonl` 是进程数据中最大的文件，因此有[单独的清理规则](#垃圾回收-gc)：`raw_retention_days` 和 `raw_max_total_mb`。
- Raw capture 是**正交的 kernel 级配置**——独立于 `features` 档案，因此 `baseline` 档案不会关闭它。

落盘后可通过 `rnix strace <pid> --raw`、Dashboard inspector 的 **Raw I/O** 视图，以及 `get_raw_capture` IPC 方法事后查询。详见 [调试 › 原始 LLM I/O](/zh/guide/debugging#raw-llm-io)。

### 其他小节

以下均为默认值：

```yaml
checkpoint:                    # 运行中的进程多久保存一次
  interval_steps: 5            # 每隔这么多步……
  interval_seconds: 30         # ……或这么多秒，先到者为准

intent:                        # rnix apply
  timeout: "30m"               # 每个子任务
  max_steps: 90                # 每个子任务
  max_tokens: 1500000          # 每个子任务
  max_attempts: 3              # 每个子任务的尝试次数
  history_max: 200             # 保留的已结束意图数；0 = 全部

memory:
  enabled: true
  writeback:
    enabled: true
  recall:
    enabled: true
    max_results: 20
  user_profile:
    enabled: true

immune:
  enabled: true
  warn_only: true              # 只报告异常，不停止进程
  threat_ttl_days: 30          # 0 = 永不过期
  max_threats: 500             # 0 = 不限

shell:
  command_timeout_seconds: 120 # Bash 工具的默认时限

web:
  allow_private_network: false # 是否允许 WebFetch 访问本机和内网地址
```

参见[记忆系统](/zh/guide/memory-system)、[意图系统](/zh/guide/intent-system)、[智能涌现](/zh/guide/emergence)和 [Web 搜索](/zh/guide/web-search#本机与内网地址)。

---

## providers.yaml — LLM 提供商

定义可用的 LLM 提供商。位于 `~/.config/rnix/providers.yaml`（全局）和可选的 `.rnix/providers.yaml`（项目，合并到全局之上）。

```yaml
version: "1"
default_provider: deepseek

providers:
  - name: claude
    driver: claude-cli
    default_model: haiku

  - name: cursor
    driver: cursor-cli
    command: agent

  - name: groq
    driver: openai
    base_url: https://api.groq.com/openai/v1
    default_model: llama-3.3-70b-versatile
    api_key_env: GROQ_API_KEY

  - name: ollama
    driver: openai
    base_url: http://localhost:11434/v1
    default_model: llama3

  - name: deepseek
    driver: openai
    base_url: https://api.deepseek.com
    default_model: deepseek-flash
    api_key_env: DEEPSEEK_API_KEY
```

### 字段

| 字段 | 类型 | 描述 |
|-------|------|------|
| `version` | `string` | 配置格式版本（`"1"`） |
| `default_provider` | `string` | 未指定时使用的提供商，必须在列表中。未设置时使用列表中的第一个 |
| `providers[].name` | `string` | 提供商名称，映射到 `/dev/llm/<name>`。只能含字母、数字、`_` 和 `-`，不可重复 |
| `providers[].driver` | `string` | 驱动类型（8 选 1）：`claude-cli`、`cursor-cli`、`qwen-cli`、`codex-cli`、`openai`、`openai-responses`、`gemini`、`anthropic`（另有测试用的 `replay`） |
| `providers[].command` | `string` | 覆盖 CLI 驱动的二进制名称 |
| `providers[].default_model` | `string` | 默认模型名称 |
| `providers[].base_url` | `string` | API 基础 URL（HTTP 驱动） |
| `providers[].api_key_env` | `string` | 存放 API 密钥的环境变量名（HTTP 驱动）。CLI 驱动使用其 CLI 自己的登录 |
| `providers[].timeout_sec` | `int` | 提供商多久没有任何输出就取消请求（秒）。`mode: call` 时限制整个请求。`0` = 默认值（HTTP 驱动 5 分钟，CLI 驱动 15 分钟） |
| `providers[].grace_sec` | `int` | CLI 在 `SIGTERM` 与 `SIGKILL` 之间的宽限期；`0` = 驱动默认值（20 秒） |
| `providers[].models` | `map` | 按模型名分键的元数据：`<model>: {context_window: N}`，用于推导 `context_budget`（context_window × 0.9），也是上下文用量和 compact 的 token 刻度。全局和项目级 `providers.yaml` 都会读取 |

更多高级提供商选项（`mode`、`max_tokens`、`cost_per_token`、`max_concurrency`、`thinking_budget`、`thinking_mode`、`thinking_display`、`thinking_binding`、`reasoning_effort`、`reasoning_summary`、`max_tokens_field`、`extra_args`、`permission_mode`、`sandbox_mode`）见 [LLM 提供商 › 高级提供商选项](/zh/guide/llm-providers#高级提供商选项)。

### 驱动类型

| 驱动 | 工作原理 | 示例 |
|--------|-------------|----------|
| `claude-cli` | 调用 Claude Code CLI（`claude -p`） | Anthropic Claude |
| `cursor-cli` | 调用 Cursor CLI（`agent --print`） | Cursor |
| `qwen-cli` | 调用 Qwen Code CLI | Qwen Code |
| `codex-cli` | 调用 OpenAI Codex CLI | OpenAI Codex |
| `openai` | 通过官方 OpenAI SDK 调用 Chat Completions | OpenAI、DeepSeek、Ollama、Groq、OpenRouter 等任意 OpenAI 兼容端点 |
| `openai-responses` | OpenAI Responses API | OpenAI 新款推理模型（工具 + 推理） |
| `gemini` | 原生 Gemini API | Google Gemini |
| `anthropic` | 官方 Anthropic SDK | Claude（经 API，非 CLI） |

### 提供商解析优先级

1. `--provider` CLI flag（最高优先级）
2. `agent.yaml` → `models.provider` 字段
3. 合并后的 `providers.yaml` 的 `default_provider`，未设置则取列表中的第一个

完全没有 `providers.yaml` 时，Rnix 使用内置列表：`deepseek`（默认）、`claude` 和 `cursor`。

### 模型解析优先级

1. `--model` CLI flag
2. `agent.yaml` → `models.preferred` 字段
3. 提供商的 `default_model`
4. 驱动内置默认值

### 推理强度（Reasoning Effort） {#reasoning-effort}

在提供商上（或按 spawn）设置 `reasoning_effort` 以控制离散的推理强度。该值原样透传给提供商，通过四级兜底解析（按 spawn → agent → 提供商 → 原生默认）。Gemini 的强度等级与 `thinking_budget` 互斥（以等级为准）。Anthropic 中两者相互独立：effort 写入 `output_config.effort`，`thinking_mode`（设了 effort 时推导为 `adaptive`）决定思考类型，`thinking_budget` 只用于 Claude 4.5 的 extended thinking。详情与大小写注意见 [LLM 提供商 › 推理强度](/zh/guide/llm-providers#reasoning-effort)。

### API 密钥管理

API 密钥通过环境变量引用——绝不直接存储在配置文件中。优先从项目 `.env` 文件解析，再回退到 daemon 的环境。设置了 `api_key_env` 但变量不存在时，请求以认证错误失败，不会发出任何内容。

项目的 `providers.yaml` 不能把全局 `providers.yaml` 使用的 key 发往全局配置中没有用它的地址，这类请求会被拒绝。要在项目中使用其他地址，请把 key 写进项目自己的 `.env`，或在全局文件中添加一个使用该 `base_url` 的提供商。

---

## web-search.yaml — Web 搜索后端

配置 `/dev/web` 设备的搜索后端。位于 `~/.config/rnix/web-search.yaml`（全局）或 `.rnix/web-search.yaml`（项目，优先）。

```yaml
version: "1"
default_backend: tavily
backends:
  - name: tavily
    driver: tavily
    api_key_env: TAVILY_API_KEY
    max_results: 5
    search_depth: basic

  - name: exa
    driver: exa
    api_key_env: EXA_API_KEY
    num_results: 5

  - name: local-searxng
    driver: searxng
    base_url: http://localhost:8888
```

项目文件完全覆盖全局文件（不合并）。详见 [Web 搜索](/zh/guide/web-search)。

---

## 环境文件（.env）

把项目的 API 密钥等变量写在项目根目录（`.rnix/` 所在目录）的 `.env` 文件中。

### 加载顺序

后面的文件覆盖前面的：

1. `.env` — 基础环境
2. `.env.local` — 本地覆盖（应加入 .gitignore）
3. `.env.{RNIX_ENV}` — 环境特定（如 `.env.production`）
4. `.env.{RNIX_ENV}.local` — 环境特定的本地覆盖

### 语法

```bash
# 注释
GROQ_API_KEY=abc123                  # 空格之后的注释
export EXA_API_KEY=abc123            # 允许写 "export"
GREETING="line one\nline two"        # 双引号：支持转义 \n \t \" \\
LITERAL='kept as $written'           # 单引号：不转义
```

带引号的值可以跨多行。`$NAME` 不会展开。无法解析的行会被跳过，并给出带行号的警告，其余行照常加载。

### RNIX_ENV

`RNIX_ENV` 环境变量选择要加载的环境文件集。默认：`development`。

```bash
RNIX_ENV=production rnix -i "部署服务"
```

### 项目隔离

每次 spawn 都会重新读取这些文件，且只对该进程生效。变量不会加入 daemon 的环境，因此共享同一 daemon 的项目看不到彼此的变量。

---

## init.yaml — 启动服务与监督树

定义 daemon 启动时运行的服务（services）与受监督的 agent 树（supervisors）。daemon 是单一的每用户进程，因此启动配置是**全局关注点**：该文件**只**从 `~/.config/rnix/init.yaml` 读取，项目级 `.rnix/init.yaml` **永远不会**被读取。

`rnix init` 会在此写入一个默认空服务列表的脚手架。支持两个顶层小节：`services` 和 `supervisors`。

```yaml
services:
  - name: skills
    type: skill_registry
    required: false
    config:
      scan_path: lib/skills

  - name: mcp
    type: mcp_manager
    required: false

supervisors:
  - name: monitors
    strategy: one_for_one
    max_restarts: 3
    max_window: 60s
    required: false
    children:
      - name: health-monitor
        intent: "Monitor system health and report anomalies"
        model: deepseek-flash
        restart: permanent
```

### Services

`services` 是一个**数组**，每项为一个 `ServiceConfig`。

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|------|
| `name` | `string` | 必填 | 服务显示名 |
| `type` | `string` | 必填 | 注册的服务类型——`skill_registry`、`mcp_manager`、`log_aggregator` 之一 |
| `required` | `bool` | `false` | `true` = 该服务失败则启动中止；`false` = 警告并继续 |
| `config` | `map` | `{}` | 类型特定的键值选项（`skill_registry` 接受 `scan_path`，`mcp_manager` 接受 `config_path`） |

> 即使省略，`mcp_manager` 也会被**隐式**加载，因此全局 `mcp.yaml` 中的服务器始终可以用 `rnix mcp test` 测试。用户显式声明的 `mcp_manager` 优先于隐式加载。

### Supervisors

`supervisors` 是一个**数组**，每项为一个 `SupervisorConfig`，描述一棵长期运行的受监督 agent 树。

| 字段 | 类型 | 默认值 | 描述 |
|-------|------|---------|------|
| `name` | `string` | 必填 | 监督树显示名 |
| `strategy` | `string` | `one_for_one` | 重启策略：`one_for_one`、`one_for_all` 或 `rest_for_one` |
| `max_restarts` | `int` | `3` | `max_window` 窗口内的最大重启次数 |
| `max_window` | `duration` | `60s` | 重启计数的滑动窗口 |
| `required` | `bool` | `false` | `true` = 失败时启动中止（并回滚）；`false` = 警告并继续 |
| `children` | `[]object` | `[]` | 该树监督的子进程 |

`children` 下每一项为一个 `ChildConfig`：

| 字段 | 类型 | 描述 |
|-------|------|------|
| `name` | `string` | 子进程显示名 |
| `intent` | `string` | 子 agent 的 intent 字符串 |
| `agent` | `string` | 命名的 agent 定义（可选；空 = 通用） |
| `model` | `string` | 模型覆盖 |
| `provider` | `string` | 提供商覆盖 |
| `context_budget` | `int` | 单次 LLM 调用的输入 token 上限 |
| `restart` | `string` | `permanent`（默认）：总是重启；`transient`：仅失败后重启；`temporary`：不重启 |

---

## compose.yaml — 多 Agent 工作流

Compose 文件定义基于 DAG 的多 agent 工作流。位于 `.rnix/compose.yaml`。

```yaml
version: "1.0"
intent: "Code review workflow"
model: "deepseek-flash"

agents:
  analyzer:
    intent: "Analyze kernel/kernel.go code quality"
    agent: "code-analyst"

  doc-gen:
    intent: "Generate improvement documentation"
    depends_on:
      analyzer: completed

  checker:
    intent: "Verify analysis and documentation quality"
    depends_on:
      doc-gen: completed
```

### 顶层字段

| 字段 | 类型 | 描述 |
|-------|------|------|
| `version` | `string` | 必填，`"1.0"` |
| `intent` | `string` | 必填，整体工作流描述 |
| `model` | `string` | 全局默认模型（agent 可覆盖） |
| `provider` | `string` | 全局默认提供商（agent 可覆盖） |
| `reasoning_effort` | `string` | spec 级推理强度默认值（透传；agent 可覆盖） |
| `tools` | `[]string` | 没有自己 `tools` 的 agent 的工具限制 |
| `token_budget` | `int` | 工作流中所有 agent 共享的 token 数 |
| `max_parallel` | `int` | 最多同时运行多少个 agent；`0` = 不限 |
| `agents` | `map` | 必填，Agent 定义 |

### Agent 字段

| 字段 | 类型 | 描述 |
|-------|------|------|
| `intent` | `string` | 必填，该 agent 的任务描述 |
| `agent` | `string` | 使用的 agent 定义。不写时，如果有与节点同名的 agent 就使用它 |
| `model` | `string` | 该 agent 的模型覆盖 |
| `provider` | `string` | 该 agent 的提供商覆盖 |
| `reasoning_effort` | `string` | 该 agent 的推理强度覆盖（透传） |
| `tools` | `[]string` | 该 agent 只能使用这些工具 |
| `skills` | `[]string` | 在 agent 自带 skill 之外额外加载的 skill |
| `priority` | `string` | 占 `token_budget` 的份额：`high`、`normal`、`low` |
| `max_tokens` | `int` | 该 agent 的 token 上限 |
| `timeout_ms` | `int` | 时限（毫秒） |
| `depends_on` | `map` | 依赖：`<上游>: completed` |
| `candidates` | `[]string` | 候选 agent，由历史表现最好的一个执行 |
| `sla` | `object` | 运行后检查的期望 |

未知字段会报错，以 `x-` 开头的除外。详见 [Compose](/zh/guide/compose)。

### 运行 Compose 工作流

```bash
rnix compose up          # 运行工作流
rnix compose up --json   # JSON 输出
rnix compose down        # 停止所有 compose 进程
rnix compose resume --node <name>  # 恢复失败的 DAG 节点
```

---

## Agent 清单 — agent.yaml

每个 Agent 由 `agents/<name>/` 目录下的 `agent.yaml` 和 `instructions.md` 两个文件定义，缺一不可（全局：`~/.config/rnix/agents/`，项目：`.rnix/agents/`）。

```yaml
name: code-analyst
description: "Code quality analysis agent"
models:
  provider: deepseek
  preferred: deepseek-flash
  fallback: deepseek-v4-pro
max_steps: 20
max_tokens: 50000
skills:
  - code-analysis
  - security-scan
mcp:
  - github              # 在 mcp.yaml 中定义的服务器
```

### 字段

| 字段 | 类型 | 必填 | 描述 |
|-------|------|----------|------|
| `name` | `string` | 是 | 唯一 agent 标识 |
| `description` | `string` | 否 | 可读描述 |
| `models` | `object` | 否 | LLM 模型偏好 |
| `models.provider` | `string` | 否 | LLM 提供商名称 |
| `models.preferred` | `string` | 否 | 首选模型 |
| `models.fallback` | `string` | 否 | 回退模型名，主模型请求失败时使用 |
| `models.fallback_provider` | `string` | 否 | 回退模型所属的提供商；空 = 同提供商 |
| `models.reasoning_effort` | `string` | 否 | agent 级推理强度默认值（透传，不校验/不转换大小写）；空 = 沿用提供商快照 |
| `context_budget` | `int` | 否 | 单次 LLM 调用的最大输入 token 数。还需要调用工具的步骤超限时，先压缩一次上下文；仍不够则进程自行挂起（退出码 3，`context_full`），可通过 resume 恢复。对 CLI 提供商不生效。`0` = 自动推导为 `context_window × 0.9`；显式设置的值会截断为 `min(budget, context_window)`。 |
| `ctx_size` | `int` | 否 | 可选的上下文消息条数上限。未设或 `0` = 不设上限。resume 后不保留 |
| `compact_timeout` | `string` | 否 | 上下文压缩超时，如 `"3m"`。未设时取提供商 `timeout_sec` × 4（不低于 30 秒）。不能用来禁用压缩 |
| `loop_threshold` | `int` | 否 | 动作、输入、结果都相同的步骤重复多少次发循环警告，2 倍时挂起。默认 `30`；负数禁用该轨道 |
| `coarse_loop_threshold` | `int` | 否 | 忽略输入、动作与结果相同的步骤重复多少次发警告，2 倍时挂起。默认 `60`；负数禁用该轨道 |
| `max_steps` | `int` | 否 | 最大推理步数。`0` = 不限。 |
| `max_tokens` | `int` | 否 | 最大总 token 数（0 = 无限制） |
| `max_cost` | `float64` | 否 | 单进程成本预算（美元，0 = 无限制） |
| `step_timeout` | `string` | 否 | 单步超时，duration 字符串如 `"10m"`（默认 `"5m"`；`"0"` = 禁用） |
| `skills` | `[]string` | 否 | 引用的 skill 名称 |
| `deferred_skills` | `[]string` | 否 | 只加载名称和描述的 skill；agent 需要时再加载正文 |
| `tools` | `[]string` | 否 | agent 级工具声明，与 skill 的 allowed-tools 取并集 |
| `planning` | `bool` | 否 | 启用规划能力（未设置时默认 `true`） |
| `project_doc` | `bool` | 否 | 将项目根 `AGENTS.md` 注入 system prompt（默认 `true`；设为 `false` 禁用） |
| `language` | `string` | 否 | 首选响应语言（如 `Chinese`、`English`）；空 = 无偏好 |
| `mcp` | `[]string` | 否 | 要挂载的 MCP 服务器名，在 `mcp.yaml` 中定义 |

### MCP 服务器

`mcp` 只写名称，服务器本身在 `mcp.yaml`（全局或项目）中定义。引用了未定义的名称时，agent 加载失败。

```yaml
# ~/.config/rnix/mcp.yaml 或 .rnix/mcp.yaml
servers:
  github:
    command: npx
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "${GITHUB_TOKEN}"
```

全部字段见 [MCP 集成](/zh/guide/mcp-integration#mcp-yaml-字段)。

---

## Skill 定义 — SKILL.md

Skill 遵循 [agentskills.io](https://agentskills.io/) 标准，使用 YAML frontmatter + Markdown 正文。存储采用四路径模型（project/user × native/agents namespace）：

| 路径 | Scope | Namespace | 优先级 |
|------|-------|-----------|--------|
| `<project>/.rnix/skills/` | project | native | 1（最高） |
| `<project>/.agents/skills/` | project | agents | 2 |
| `~/.config/rnix/skills/` | user | native | 3 |
| `~/.agents/skills/` | user | agents | 4（最低） |

详见 [Skill 包管理](/zh/guide/skill-packages)。

```markdown
---
name: code-analysis
description: >
  分析代码质量，识别 bug、性能问题和安全漏洞。
allowed-tools: Read Grep Bash WebSearch
metadata:
  author: rnix
  version: "1.0"
  tags: "code, quality"
---

# 代码分析

## 使用场景
...

## 工作流程
1. 读取源文件
2. 运行分析工具
3. 生成报告
```

### Frontmatter 字段

| 字段 | 类型 | 必填 | 描述 |
|------|------|------|------|
| `name` | `string` | 是 | 唯一 skill 标识 |
| `description` | `string` | 是 | 简短描述（约 100 token）。缺少时该 skill 会被跳过 |
| `allowed-tools` | `string` 或列表 | 否 | 工具名或设备路径，以空格分隔 |
| `metadata` | `map` | 否 | 任意键值对 |
| `search_hint` | `string` | 否 | 帮助 agent 找到该 skill 的关键词 |

### allowed-tools 与安全

agent 可以使用其 skill 在 `allowed-tools` 中列出的工具，以及 `agent.yaml` 的 `tools` 字段中的工具。每一项可以是工具名，也可以是设备路径，后者代表该设备的全部工具：

| 设备 | 工具 |
|------|------|
| `/dev/fs` | `Read`、`Write`、`Edit`、`Glob`、`Grep` |
| `/dev/shell` | `Bash` |
| `/dev/web` | `WebSearch`、`WebFetch` |
| `/dev/lsp` | `LSP` |
| `/dev/tty` | `AskUserQuestion` |
| `/dev/tasks` | `TaskCreate`、`TaskGet`、`TaskList`、`TaskUpdate` |
| `/dev/cron` | `CronCreate`、`CronDelete`、`CronList` |

- 有多个 skill 时，各列表取**并集**。
- agent 和它的 skill 都没有声明任何工具时，**没有限制**。声明了工具但一个都不认识时，spawn 失败。
- 子进程的工具不会多于父进程。
- `agent.yaml` 中列出的 MCP 服务器自动获得许可。
- CLI 提供商（`claude-cli`、`codex-cli` 等）运行自己的工具，这些限制对它们不生效。请使用它们的[权限模式](/zh/guide/llm-providers#权限模式-permission-mode)或[沙箱模式](/zh/guide/llm-providers#codex-沙箱模式-sandbox-mode)。

---

## 环境变量

| 变量 | 描述 |
|----------|-------------|
| `RNIX_ENV` | 选择 `.env` 文件加载环境（默认：`development`） |
| `RNIX_ASCII` | 设为 `1` 强制 ASCII 模式（禁用 Unicode） |
| `RNIX_FEATURE_PROFILE` | 特性档案覆盖：`baseline`、`core`、`adaptive`、`full`、`custom` |
| `RNIX_DATA_DIR` | 覆盖数据目录（默认：`~/.local/share/rnix`） |
| `RNIX_SERVE_TOKEN` | `rnix serve` 的客户端必须发送的 API key |
| `XDG_CONFIG_HOME` | 覆盖全局配置目录（默认：`~/.config`） |
| `XDG_DATA_HOME` | 未设置 `RNIX_DATA_DIR` 时数据目录的上级目录 |
| `XDG_RUNTIME_DIR` | 用于确定 socket 路径 |
| `TAVILY_API_KEY` | Tavily 搜索 API 密钥（`/dev/web` 自动检测） |
| `EXA_API_KEY` | Exa 搜索 API 密钥（`/dev/web` 自动检测） |
| `RNIX_SEARCH_URL` | SearXNG 实例 URL（`/dev/web` 自动检测） |
| `HTTPS_PROXY`、`HTTP_PROXY`、`NO_PROXY` | `WebSearch` 和 `WebFetch` 使用的代理 |

## Socket 路径

Daemon socket 位置优先级：

1. `$XDG_RUNTIME_DIR/rnix/rnix.sock`
2. `/tmp/rnix-{uid}/rnix.sock`（回退）

目录权限：`0700`（仅当前用户）。

---

## 相关文档

- [快速上手](/zh/guide/quick-start) — 安装与首次运行
- [LLM 提供商](/zh/guide/llm-providers) — 提供商详情和 serve 网关
- [Web 搜索](/zh/guide/web-search) — 搜索后端配置
- [Skill 包管理](/zh/guide/skill-packages) — 多 scope skill 管理
- [进程恢复](/zh/guide/process-resume) — GC 配置和进程恢复
- [MCP 集成](/zh/guide/mcp-integration) — MCP 服务器配置
- [智能涌现](/zh/guide/emergence) — 涌现架构与特性档案映射
- [核心概念](/zh/guide/concepts) — 进程、VFS、Agent/Skill 模型
- [参考手册](/zh/reference/) — 完整 API 和 CLI 参考
