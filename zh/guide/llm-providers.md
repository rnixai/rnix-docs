# LLM 提供商与 Serve 网关

Rnix 通过声明式配置支持多个 LLM 提供商，并将它们作为 OpenAI 兼容的 HTTP API 网关对外暴露。

---

## 多提供商配置

### providers.yaml

在 `~/.config/rnix/providers.yaml`（全局）或 `.rnix/providers.yaml`（项目，见[项目级 Provider 覆盖](#项目级-provider-覆盖)）中声明式定义 LLM 提供商。每个提供商对应一个 VFS 设备 `/dev/llm/<name>`。全局文件在 daemon 启动时读取，项目文件在每次 spawn 时读取。

```yaml
version: "1"
default_provider: deepseek

providers:
  - name: claude
    driver: claude-cli
    default_model: haiku

  - name: cursor
    driver: cursor-cli
    command: agent              # CLI 二进制命令名（默认："agent"）

  - name: ollama
    driver: openai
    base_url: http://localhost:11434/v1
    default_model: llama3

  - name: groq
    driver: openai
    base_url: https://api.groq.com/openai/v1
    api_key_env: GROQ_API_KEY
    default_model: llama-3.3-70b-versatile

  - name: deepseek
    driver: openai
    base_url: https://api.deepseek.com
    api_key_env: DEEPSEEK_API_KEY
    default_model: deepseek-flash
    models:
      deepseek-flash: {context_window: 1000000}

  - name: gemini
    driver: gemini
    api_key_env: GOOGLE_API_KEY
    default_model: gemini-2.0-flash

  - name: openai
    driver: openai-responses     # Responses API：新款 OpenAI 模型可同时用工具和推理
    api_key_env: OPENAI_API_KEY
    default_model: gpt-5.1

  - name: anthropic-api
    driver: anthropic
    api_key_env: ANTHROPIC_API_KEY
    default_model: claude-sonnet-5-5
    reasoning_effort: high       # thinking_mode 留空 → adaptive

  - name: qwen
    driver: qwen-cli
    default_model: qwen3-coder
```

### 驱动类型

| 驱动 | 工作方式 | 示例 |
|------|---------|------|
| `claude-cli` | 调用 Claude Code CLI（`claude -p`） | Anthropic Claude |
| `cursor-cli` | 调用 Cursor CLI（`agent --print`） | Cursor |
| `qwen-cli` | 调用通义千问 Code CLI（`qwen --output-format json …`） | Qwen Code |
| `codex-cli` | 调用 OpenAI Codex CLI | OpenAI Codex |
| `openai` | 通过 OpenAI 官方 SDK（`openai-go/v3`）调用 Chat Completions，同时服务所有 OpenAI 兼容端点 | OpenAI、DeepSeek、Ollama、Groq、OpenRouter、GLM |
| `openai-responses` | OpenAI Responses API（`POST /responses`），无状态，支持工具与推理项回放 | OpenAI 新款推理模型 |
| `gemini` | 原生 Gemini API（`google.golang.org/genai`） | Google Gemini |
| `anthropic` | Anthropic 官方 SDK（`anthropic-sdk-go`） | Claude（通过 API，非 CLI）；DeepSeek `/anthropic` 端点 |
| `replay` | 按脚本返回预设响应，用于确定性测试 | `rnix agtest`（不用于生产） |

### CLI 命令别名

CLI 驱动通过调用二进制命令与 LLM 交互。使用 `command` 字段覆盖默认命令名：

| 驱动 | 默认命令 |
|------|---------|
| `claude-cli` | `claude` |
| `cursor-cli` | `agent` |
| `qwen-cli` | `qwen` |
| `codex-cli` | `codex` |

```yaml
- name: cursor
  driver: cursor-cli
  command: cursor-agent   # 覆盖默认的 "agent"
```

### 提供商解析

Spawn 智能体时，提供商按以下优先级解析：

1. `--provider` CLI flag（最高优先级）
2. `agent.yaml` → `models.provider`
3. 合并后的 `providers.yaml` 的 `default_provider`，未设置则取列表中的第一个

完全没有 `providers.yaml` 时使用内置列表：`deepseek`（默认）、`claude` 和 `cursor`。

### 提供商降级

agent 可以指定第二个模型，在主模型无法响应时使用：

```yaml
# agent.yaml
models:
  provider: groq
  preferred: llama-3.3-70b-versatile
  fallback: llama3               # 模型名
  fallback_provider: ollama      # 空 = 同提供商
```

- 请求最终失败时才使用备选模型。连接中断这类可能自行恢复的错误会先重试；额度耗尽则[挂起进程](#限流与额度)。
- 只对这一次请求生效，下一步仍先使用主模型。
- `--fallback-model` 和 `--fallback-provider` 在单次运行中覆盖清单设置。
- 如果 `--provider` 指定的提供商与清单不同，则不使用清单中的备选模型。

### 健康检查

daemon 启动时检查 HTTP 提供商，失败的稍后会再次检查。`rnix daemon status` 在输出末尾列出结果：

```
providers:
  claude       unchecked (claude-cli)
  deepseek     healthy (openai)
  groq         unconfigured (openai)
  ollama       unhealthy (openai)
```

| 状态 | 含义 |
|------|------|
| `healthy` | 端点有响应 |
| `unhealthy` | 端点无法访问或返回错误 |
| `unconfigured` | daemon 的环境中没有设置 `api_key_env` 指定的变量 |
| `unchecked` | 未检查，例如 CLI 提供商 |

状态仅供参考，不会阻止使用该提供商。要详细检查配置、key 和 CLI 程序（包括当前项目的 `.env` 文件），请运行 `rnix doctor`。加上 `--probe` 还会向每个提供商发送一个小请求，会消耗少量 token。

### 高级提供商选项

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `mode` | `string` | `"stream"` | 响应模式：`"stream"` 为 SSE 流式，`"call"` 为单次响应 |
| `max_tokens` | `int` | `0` | 每次 LLM 调用的最大输出 token 数；`0` = 驱动默认值 |
| `cost_per_token` | `float64` | `0` | 每 token 成本（美元），用于预算追踪；`0` 禁用成本追踪 |
| `thinking_budget` | `int` | `0` | 旧式思考预算 token 数（`gemini` ≤2.5、Claude 4.5 的 `anthropic` extended thinking）；`0` 禁用。新模型改用 `reasoning_effort` |
| `reasoning_effort` | `string` | `""` | 透传给提供商的离散推理强度（见下文）；为空时使用提供商原生默认 |
| `extra_args` | `string[]` | `[]` | 传递给 CLI 的额外参数（仅 `claude-cli`、`qwen-cli`、`codex-cli`） |
| `timeout_sec` | `int` | `0` | 提供商多久没有任何输出就取消请求（秒）。`mode: call` 时限制整个请求。`0` = 默认值（HTTP 驱动 5 分钟，CLI 驱动 15 分钟） |
| `grace_sec` | `int` | `0` | CLI 在 `SIGTERM` 与 `SIGKILL` 之间的宽限期；`0` = 驱动默认值（20 秒） |
| `max_concurrency` | `int` | `0` | 所有进程对该提供商同时在途的请求上限。`0` = HTTP 驱动为 4，CLI 驱动不限 |
| `permission_mode` | `string` | `bypassPermissions` | 仅 `claude-cli`，见[权限模式](#权限模式-permission-mode) |
| `sandbox_mode` | `string` | `workspace-write` | 仅 `codex-cli`，见 [Codex 沙箱模式](#codex-沙箱模式-sandbox-mode) |
| `max_tokens_field` | `string` | `max_tokens` | 仅 `openai`：输出上限写进 `max_tokens` 还是 `max_completion_tokens`（OpenAI 推理模型用后者） |
| `thinking_mode` | `string` | `""` | 仅 `anthropic`：透传到 `thinking.type`。留空时：设了 effort 用 `adaptive`，设了 budget 用 `enabled`，都没设则不发。保留值 `omit` 表示不发 thinking 字段 |
| `thinking_display` | `string` | `summarized` | 仅 `anthropic`：adaptive/enabled 思考的 `thinking.display` |
| `thinking_binding` | `string` | `""` | 仅 `anthropic`：设为 `error` 开启严格的思考块前缀校验（见下文） |
| `reasoning_summary` | `string` | `auto` | 仅 `openai-responses`：`reasoning.summary`；保留值 `off` 表示不发 |
| `models` | `map` | `{}` | 按模型名分键的元数据：`<model>: {context_window: N}`，决定上下文预算、用量显示和 compact 阈值 |

CLI 驱动使用各自 CLI 的登录和设置，忽略 `api_key_env`、`base_url`、`max_tokens` 和 `thinking_budget`。

**示例** — 带思考预算的 Gemini：

```yaml
- name: gemini-thinking
  driver: gemini
  api_key_env: GOOGLE_API_KEY
  default_model: gemini-2.5-pro
  thinking_budget: 8192
```

**示例** — DeepSeek 思考模式：

```yaml
- name: deepseek-think
  driver: openai
  base_url: https://api.deepseek.com
  api_key_env: DEEPSEEK_API_KEY
  default_model: deepseek-flash
  reasoning_effort: high
```

::: tip DeepSeek
HTTP 402（余额不足）按额度耗尽处理。
:::

### 推理强度（Reasoning Effort） {#reasoning-effort}

OpenAI、Anthropic 和 Gemini 的较新模型用离散的**强度等级**而非 token 预算表达推理强度。`reasoning_effort` 字段会原样透传给提供商——Rnix 不校验、不映射、不改名，因此厂商新增的等级无需更新 Rnix 即可使用。

```yaml
- name: gpt-high
  driver: openai
  api_key_env: OPENAI_API_KEY
  default_model: gpt-5.1
  reasoning_effort: high      # OpenAI / Anthropic 等级为小写

- name: gemini-high
  driver: gemini
  api_key_env: GOOGLE_API_KEY
  default_model: gemini-3-pro
  reasoning_effort: HIGH      # Gemini 等级为大写
```

::: warning 大小写敏感
该值透传时不做大小写归一化。Gemini 要求大写（`HIGH`），OpenAI 和 Anthropic 要求小写（`high`）。写错大小写时由提供商报错，而非 Rnix。
:::

**驱动支持** — `openai`、`openai-responses`、`anthropic`、`gemini`、`claude-cli`、`codex-cli` 会将该值转发到各自的原生接口。`cursor-cli` 和 `qwen-cli` 没有 effort 参数；配置了也会被忽略并记录警告。

**按 spawn 覆盖。** effort 也可在每次进程级设置，通过四级兜底解析（最高非空者胜出）：

1. 按 spawn —— CLI `--reasoning-effort`、`compose.yaml` 或 AgentShell `spawn --effort`
2. Agent 清单 —— `agent.yaml` 的 `models.reasoning_effort`
3. 提供商 —— `providers.yaml` 的 `reasoning_effort`
4. 提供商原生默认

```bash
# 为单次运行覆盖 effort
rnix -i "审计这个模块的竞态" --reasoning-effort high
```

::: tip
一旦在提供商上设置了 `reasoning_effort`，它就成为该提供商的事实地板——第 1、2 级可以抬高或改变它，但若都未指定，最终生效的是提供商值而非 API 原生默认。
:::

::: warning OpenAI Chat Completions 与工具
GPT-5.4 及以后的模型在 Chat Completions 上，effort 不为 `none` 时不能调用工具。这类模型请使用 `openai-responses` 驱动。
:::

与旧版 `thinking_budget` 的关系见配置指南的 [推理强度](/zh/guide/configuration#reasoning-effort) 说明。

### Claude 思考模式

`anthropic` 驱动中，effort 与思考类型是两个独立设置：

| 配置 | 结果 |
|------|------|
| 设了 `reasoning_effort`，`thinking_mode` 留空 | `thinking.type: adaptive`（Claude 5.x） |
| 设了 `thinking_budget`，`thinking_mode` 留空 | `thinking.type: enabled` 并带该预算（Claude 4.5 extended thinking） |
| `thinking_mode: <值>` | 原样发送（`adaptive`、`enabled`、`disabled` 等） |
| `thinking_mode: omit` | 完全不发 thinking 字段，只发 effort |

`thinking_display` 默认为 `summarized`，推理内容在 Dashboard 中保持可见。未配置 `max_tokens` 时，流式输出上限为 32000；`call` 模式下开启思考为 16000，未开启为 4096。未开启思考时，兼容端点为 8192，Claude 3 模型为 4096。

```yaml
- name: claude-api
  driver: anthropic
  api_key_env: ANTHROPIC_API_KEY
  default_model: claude-sonnet-5-5
  reasoning_effort: high
```

::: warning Claude 4.5 与兼容端点
Claude 4.5 及更早的模型不接受 `adaptive`，会返回 HTTP 400。这类 provider 如果只配了 `reasoning_effort`，请改为 `thinking_mode: enabled` 加 `thinking_budget`，或设 `thinking_mode: omit`。
:::

### 思考块前缀绑定（Claude 5.x）

Claude 5.x 思考块的签名绑定了产出时的提示词前缀。Rnix 自己会改写前缀（compact、清理旧工具输出、system prompt 的动态段），这会让 API 拒收旧思考块（`The block is bound to a different conversation`），或静默沿用失效的推理。

- **主动处理**：内核为每个请求记录指纹，发现本次请求不是「上次请求 + 追加消息」（恢复后的首个请求一律视为如此）时，如果历史中有带签名的思考块，`anthropic` 驱动会发送 `thinking-binding-controls` beta 头并请求 `drop_block`，由 API 只丢弃失效的块。前提是端点支持该控制（`api.anthropic.com`，或配置了 `thinking_binding: error`）且思考模式解析为 `adaptive`；否则请求保持不变。
- **报错后恢复**：API 仍返回 mismatch 错误时，进程进入恢复模式（此后每个请求都带 `drop_block`；非 adaptive 模式下改为剥离思考块），并重发一次，不占用重试预算。该状态在 resume 后保留。
- **严格模式**（可选）：`thinking_binding: error` 让每个 adaptive 请求在前缀失配时直接报错而不是静默降级，然后按同样方式恢复。

两条路径都会发 `ThinkingBinding` 事件（`prefix_rewritten`、`drop_block_latched`、`dropped`），可在 `rnix strace` 中查看。

### OpenAI Responses 驱动

`driver: openai-responses` 调用 `POST /responses`：

```yaml
- name: openai
  driver: openai-responses
  api_key_env: OPENAI_API_KEY
  default_model: gpt-5.1
  reasoning_effort: high
  reasoning_summary: auto     # 默认值；"off" 表示不请求摘要
```

- **无状态**：每个请求都发 `store: false` 和完整历史。Rnix 的 compact、清理、resume 和 fallback 都会改写历史，服务端保存的状态跟不上。
- **工具与推理跨轮回传**：推理项（含加密推理）按原顺序回放。若某一轮的工具调用变了、请求的模型变了，或归档的推理项没有加密内容，则该轮改为按普通历史重建。
- **200 流中的错误**按 HTTP 错误同样分类（限流、额度、服务端过载、上下文超长）。流没有收到终态事件就结束时视为不完整并重试，不会把半截文本当作成功返回。

### 停止原因与推理 token

`anthropic`、`openai`、`openai-responses`、`gemini` 驱动逐步记录提供商返回的停止原因（`max_tokens`、`length`、`refusal` 等），异常停止会发事件，截断不再无声无息。提供商上报的推理 token 数逐步保存（`reasoning_tokens`），并在 Dashboard inspector 中显示；只用于观测，不计入 token 总量和成本。

### 限流与额度

- **遵从服务端等待时长**：限流响应声明了重试时间（`Retry-After`）时，进程按该时长等待，而不是在同一窗口内反复重试。
- **额度挂起**：提供商报告额度窗口耗尽，或所需等待超过进程内重试预算时，进程会被挂起（`suspend_reason: quota_exhausted`）并保留状态。提供商声明了窗口重置时间时，进程会在该时间自动恢复（`resume_at_ms`）；否则用 `rnix resume` 手动恢复。Supervisor 不会重启因额度挂起的子进程。
- **并发闸门**：`max_concurrency`（HTTP 驱动默认 4）限制所有进程对同一提供商的在途请求数，避免多个进程同时重试叠加成请求风暴。
- **SDK 重试**：429/503/529 响应绕过 SDK 自带的重试，直接交给上面的处理逻辑；5xx 和网络错误保留 SDK 的退避重试。

### Codex 沙箱模式（Sandbox Mode）

`codex-cli` 驱动在沙箱中执行 shell 命令，其强度由 `sandbox_mode` 字段显式选择。驱动会下发 `codex exec --sandbox <mode>`。在 Linux 上，如果 worktree 中 `.agents` 等受保护路径是符号链接，`workspace-write` 无法执行命令；信任该项目时可改用 `danger-full-access`。

```yaml
- name: codex
  driver: codex-cli
  default_model: gpt-5.1-codex
  sandbox_mode: workspace-write   # read-only | workspace-write | danger-full-access
```

| 取值 | 行为 |
|------|------|
| `read-only` | Codex 可读取工作区但不可写入 |
| `workspace-write` | 在工作区内读写（`sandbox_mode` 为空时的**默认值**） |
| `danger-full-access` | 完全禁用沙箱——会记录一条警告；仅用于可信的项目/worktree |

::: warning 仅限 codex-cli
`sandbox_mode` **仅**对 `codex-cli` 驱动生效。在其他任何 provider 上设置都会被忽略并记录警告——它绝不会被映射为 Claude 的 `permission_mode`。对于无需沙箱的 worktree，优先使用 `sandbox_mode: danger-full-access`，而非裸的 `extra_args: [--yolo]`（后者可能与 `--sandbox` 冲突）。
:::

---

## CLI 驱动能力探测

CLI 驱动（`claude-cli`、`cursor-cli`、`qwen-cli`、`codex-cli`）运行外部的智能体 CLI，使用该 CLI 自己的工具和登录。本节其余内容针对 `claude-cli`，它会适配已安装的 CLI 版本。

### 能力探测

首次使用时，Claude CLI 驱动执行 `claude -p --help`（5s 超时）并扫描输出以检测可选标志：

| 能力 | 标志 | 效果 |
|------|------|------|
| `partialMessages` | `--include-partial-messages` | 启用流式 LLM 部分响应 |
| `addDir` | `--add-dir` | 让 CLI 能读取 agent 的 skill |
| `permissionMode` | `--permission-mode` | 控制工具执行权限 |

成功的结果会保留到 daemon 重启。若探测超时或失败，所有能力按不支持处理，至少 30 秒后再重新探测。

### 备选二进制解析

驱动先找 `claude`，再找 `openclaude`。每个名称依次在 `PATH`、`~/.local/bin`、nvm 安装的最新 Node.js 版本和 `~/.bun/bin` 中查找。

提供商配置中设置了 `command` 时，只使用该程序。

### 驱动元数据

`claude-cli` 驱动会记录它运行的程序及其支持的能力：

| 键 | 描述 | 示例 |
|----|------|------|
| `resolved_bin` | 解析后的二进制绝对路径 | `/usr/local/bin/claude` |
| `permission_mode` | 活跃的权限模式 | `bypassPermissions` |
| `cap_partial_messages` | 是否支持流式 | `"true"` / `"false"` |
| `cap_add_dir` | 是否支持目录打包 | `"true"` / `"false"` |
| `cap_permission_mode` | 是否支持权限模式 | `"true"` / `"false"` |
| `fallback_candidates` | 查找过的程序名 | `claude,openclaude` |
| `probe_duration_ms` | 探测耗时（毫秒） | `120` |

元数据记录在 strace 事件（`claude_cli.resolve`、`claude_cli.capabilities`）中，可在 Dashboard 进程详情中查看。

### Prompt 上下文注入

当进程带有项目目录或 skill 时，`claude-cli` 驱动会在首条 prompt 前面拼接一段简短的 `# Instructions` 块——让模型无需额外的工具调用即可知道自己身在何处、拥有哪些 skill：

```
# Instructions

Working directory: /path/to/project

Accessible skill bundle: <skills 目录>: code-review, web-research

# User request

<实际的 intent>
```

存放 skill 文件的目录通过 `--add-dir` 传入。CLI 不支持该选项时，只列出 skill 名称。若既无项目目录也无 skill，则原样发送 intent，不做修改。

### 权限模式（Permission Mode）

`claude-cli` 驱动在可配置的权限模式下运行，按 provider 在 `providers.yaml` 中设置：

```yaml
providers:
  - name: claude
    driver: claude-cli
    default_model: sonnet
    permission_mode: bypassPermissions   # 默认值
```

| 模式 | 行为 |
|------|------|
| `bypassPermissions` | 跳过所有权限确认（默认值） |
| `acceptEdits` | 接受文件编辑；其他需要确认的操作会被拒绝 |
| `plan` | 仅规划——不执行任何实际操作 |
| `default` | 使用 Claude CLI 的原生默认行为 |

Rnix 进程在后台运行，没有人能回答权限确认，因此默认跳过确认。

::: warning 工具限制对 CLI 驱动不生效
CLI 运行自己的工具，只受其权限模式（`codex-cli` 为沙箱模式）限制。skill 的 `allowed-tools`、`--tools` 等 Rnix 的工具限制对它不起作用；进程带有这类限制时，Rnix 会打印警告。如果依赖这些限制，请使用 HTTP 驱动。
:::

安装的 CLI 不支持 `--permission-mode` 时，会自动省略该选项。

### 故障排查

| 症状 | 可能原因 | 修复 |
|------|----------|------|
| 看不到流式中间消息，输出在完成后一次性返回 | 安装的 CLI 缺少 `--include-partial-messages` | `claude -p --help \| grep include-partial-messages`；通过 `npm update -g @anthropic-ai/claude-code` 更新 |
| CLI 报告没有使用某工具的权限 | CLI 不支持 `--permission-mode`，或 `permission_mode` 比任务所需更严格 | 用 `claude -p --help \| grep permission-mode` 检查；更新 CLI 或修改 `permission_mode` |
| 进程失败：`no claude-compatible CLI found in PATH: tried [claude openclaude]` | 二进制不在 PATH 及任何扩展搜索路径中 | 安装（`npm install -g @anthropic-ai/claude-code`）、用 `which claude` 验证，或在 `providers.yaml` 中固定 `command: /full/path/claude` |
| Dashboard 详情面板没有 `Binary:` / `Capabilities:` 行 | 该进程没有使用 `claude-cli` 驱动 | 预期行为，只有该驱动记录这些元数据 |

---

### API Key 管理

HTTP 提供商通过环境变量引用 API Key——密钥不会存储在配置文件中：

```yaml
- name: groq
  driver: openai
  api_key_env: GROQ_API_KEY   # 运行时读取 $GROQ_API_KEY
```

按以下顺序查找：

1. **项目 `.env` 文件** — 当项目含 `.rnix/` 目录时从项目根目录加载（`.env` → `.env.local` → `.env.{RNIX_ENV}` → `.env.{RNIX_ENV}.local`）
2. **Daemon 的环境变量**

两处都没有设置时，请求以认证错误失败，不会发出任何内容。

这意味着你可以为每个项目单独定义 API Key，而不会污染 daemon 的全局环境。详见[配置指南 > 环境文件](/zh/guide/configuration#环境文件-env)。

### 项目级 Provider 覆盖

项目可以通过在 `.rnix/` 中放置 `providers.yaml` 来覆盖或扩展全局 provider：

```
myproject/.rnix/providers.yaml
```

项目级 provider 与全局 provider **深度合并**——你可以只覆盖特定字段（如 `api_key_env` 或 `default_model`），无需重新定义整个 provider 列表。全局不存在的项目级 provider 会被添加为仅在该项目中可用的新 provider。

::: warning 全局 key 只发往全局配置的地址
项目不能把全局 `providers.yaml` 使用的 key 发往全局文件中没有配合该 key 使用的地址，这类请求会被拒绝。如果你信任该地址，请把它的 key 写进项目的 `.env` 文件，或在全局 `providers.yaml` 中添加一个使用该 `base_url` 的提供商。`rnix doctor` 会报告这类提供商。
:::

---

## 提示词缓存

### Anthropic 原生缓存

使用 `anthropic` 驱动时，Rnix 会自动在三个位置注入 `cache_control` 断点，以最大化跨推理步骤的缓存复用：

1. **系统提示词** — 完整的 Agent 系统提示（指令 + Skills）
2. **工具定义** — 提供给智能体的工具
3. **对话** — 最后一条消息，使每一步都能复用上一步的历史

无需额外配置。

**缓存命中率语义** — 步骤检视器的 Meta 视图展示每步的缓存命中率。`anthropic` 和 `claude-cli` 驱动的计算公式为：

```
命中率 = CacheReadInputTokens / (input_tokens + CacheReadInputTokens)
```

其他驱动的计算公式为：

```
命中率 = cached_tokens / input_tokens   （OpenAI 惯例：input 已包含 cached）
```

详见[步骤检视器](/zh/guide/dashboard#步骤检视器)。

### 启用 Anthropic 驱动

```yaml
- name: anthropic-api
  driver: anthropic
  api_key_env: ANTHROPIC_API_KEY
  default_model: claude-sonnet-5-5
```

在环境变量或项目 `.env` 文件中设置 `ANTHROPIC_API_KEY`。

---

## LLM Serve 网关

### 概述

`rnix serve` 为你的 LLM 提供商启动一个 OpenAI 兼容的 HTTP 服务器。外部工具（编辑器扩展、Web UI、其他应用）只需一个地址和一个 key 就能使用它们。

```bash
$ rnix serve --port 8080
Serving 4 providers on http://127.0.0.1:8080
API key for this run: <key> (set RNIX_SERVE_TOKEN to keep the same key)
```

| 标志 | 默认值 | 说明 |
|------|--------|------|
| `--port` | `8080` | HTTP 监听端口 |

该命令在前台运行，按 Ctrl-C 结束。

### 认证

除 `GET /health` 外，每个请求都必须带上 key：

```
Authorization: Bearer <key>
```

默认每次启动都会生成新的 key，并如上所示打印出来。要固定使用同一个 key，可以自行指定：

```bash
export RNIX_SERVE_TOKEN=<你的 key>
rnix serve
```

在 OpenAI 兼容的客户端中，把 base URL 设为 `http://127.0.0.1:8080/v1`，API key 填这个 key。

服务器只监听 `127.0.0.1`，并拒绝来自其他网站或使用其他主机名的请求。请求体上限为 **4 MB**。

### 端点

#### POST /v1/chat/completions

标准 OpenAI Chat Completions API。`model` 参数选择提供商和模型：

**请求体字段：**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `model` | `string` | 是 | 模型标识符（提供商名或 `provider:model`） |
| `messages` | `array` | 是 | 消息数组（`{role, content}`），至少 1 条。`content` 必须是字符串 |
| `stream` | `bool` | 否 | 启用 SSE 流式响应 |
| `temperature` | `float64` | 否 | 采样温度 |
| `max_tokens` | `int` | 否 | 最大生成 token 数 |

不支持工具调用和图片。

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer $RNIX_SERVE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "ollama",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

**模型路由：**

| model 值 | 解析方式 |
|----------|---------|
| `"ollama"` | 提供商 `ollama` 及其 `default_model` |
| `"groq:llama-3.3-70b"` | 提供商 `groq` 及指定的模型 |
| `"llama-3.3-70b"` | 反向查找：找到 `default_model` 匹配的提供商 |
| `"unknown"` | 回退到 `default_provider`，输入视为模型名 |

`provider:model` 中的提供商不存在时，返回 `404` 并附带可用提供商列表。

**流式响应** — 设置 `"stream": true` 获取 SSE 响应：

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer $RNIX_SERVE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"model": "ollama", "messages": [{"role": "user", "content": "Hello"}], "stream": true}'
```

流式响应以 `data: [DONE]\n\n` 结尾（符合 OpenAI SSE 规范）。

**响应格式（非流式）：**

```json
{
  "id": "chatcmpl-1234567890",
  "object": "chat.completion",
  "created": 1711600000,
  "model": "ollama",
  "choices": [
    {
      "index": 0,
      "message": {"role": "assistant", "content": "Hello! How can I help?"},
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 10,
    "completion_tokens": 25,
    "total_tokens": 35
  }
}
```

#### GET /v1/models

列出提供商及其默认模型。未通过健康检查或缺少 API key 的提供商不会列出。设置了 `default_model` 的提供商会生成两个条目：

```json
{
  "object": "list",
  "data": [
    {"id": "claude", "object": "model", "created": 1711600000, "owned_by": "claude"},
    {"id": "claude:haiku", "object": "model", "created": 1711600000, "owned_by": "claude"},
    {"id": "ollama", "object": "model", "created": 1711600000, "owned_by": "ollama"},
    {"id": "ollama:llama3", "object": "model", "created": 1711600000, "owned_by": "ollama"}
  ]
}
```

#### GET /health

表示服务器正在运行，并给出已配置的提供商数量。不需要 key：

```json
{"providers": 4, "status": "ok"}
```

### 错误响应

所有错误遵循 OpenAI 错误格式：

```json
{
  "error": {
    "message": "Provider 'xyz' not found. Available providers: claude, cursor",
    "type": "invalid_request_error",
    "code": "model_not_found"
  }
}
```

| HTTP 状态码 | 错误码 | 场景 |
|------------|--------|------|
| `400` | `invalid_request` | JSON 无效、缺少 `model` 或 `messages` |
| `401` | `invalid_api_key` | 缺少 key 或 key 错误 |
| `403` | `forbidden_host`、`forbidden_origin` | 请求使用其他主机名，或来自其他网站 |
| `404` | `model_not_found` | 提供商不存在 |
| `502` | `upstream_error` | 提供商返回错误或空响应 |
| `504` | `timeout` | 提供商未按时响应 |

流式响应中途出错时，会发送一个 `data:` 事件，错误码为 `stream_error`。

### 提供商配置

`rnix serve` 独立于 daemon 运行，启动时自行加载提供商：当前目录有 `providers.yaml` 时使用它，否则使用 `~/.config/rnix/providers.yaml`。它不读取项目的 `.rnix/` 目录和 `.env` 文件，因此提供商的 API key 必须设置在启动它的环境中。修改配置后需要重启。

---

## 相关文档

- [配置](/zh/guide/configuration) — 所有配置文件
- [Agent 与 Skill](/zh/guide/agents-and-skills) — Agent 配置中的提供商选择
- [参考手册](/zh/reference/) — /dev/llm/* 的 VFS 路径规范
