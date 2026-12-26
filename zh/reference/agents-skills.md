## 3. Agent 和 Skill 清单

### 3.1 agent.yaml 字段说明

Agent 是目录 `agents/<name>/`，内含 `agent.yaml` 和 `instructions.md`，两个文件都必须有。`agent.yaml` 的字段：

| 字段 | 类型 | 是否必需 | 说明 |
|------|------|---------|------|
| `name` | `string` | 必需 | Agent 名称（唯一标识符） |
| `description` | `string` | 可选 | Agent 描述 |
| `models` | `AgentModels` | 可选 | LLM 模型偏好（见 [3.2](#_3-2-agentmodels-子结构)） |
| `skills` | `[]string` | 可选 | spawn 时加载的 Skill；找不到时加载失败 |
| `deferred_skills` | `[]string` | 可选 | spawn 时只告知存在的 Skill；Agent 用 `ToolSearch` 找到、用 `Skill` 加载 |
| `tools` | `[]string` | 可选 | Agent 可用的工具，与各 Skill 的 `allowed-tools` 取并集 |
| `mcp` | `[]string` | 可选 | `mcp.yaml` 中定义的 MCP 服务器名称 |
| `planning` | `bool` | 可选 | 启用 planning 能力（未设置 = `true`） |
| `max_steps` | `int` | 可选 | 最大推理步数（`0` = 不限制，即默认值） |
| `max_tokens` | `int64` | 可选 | 单进程 token 预算（`0` = 不限制） |
| `max_cost` | `float64` | 可选 | 单进程成本预算（USD，`0` = 不限制） |
| `context_budget` | `int` | 可选 | 单步提示词的 token 上限；未设 = 模型 `context_window` 的 90%。超出时先压缩一次，仍超出则挂起进程。不用于 CLI 提供商 |
| `ctx_size` | `int` | 可选 | 上下文消息条数上限（`0` = 不设上限，即默认值） |
| `compact_timeout` | `string` | 可选 | 压缩超时（如 `"3m"`）；未设 = 提供商 `timeout_sec` × 4，不低于 30 秒 |
| `loop_threshold` | `int` | 可选 | 细粒度循环检测阈值（默认 `30`，2 倍时挂起；负数 = 禁用） |
| `coarse_loop_threshold` | `int` | 可选 | 粗粒度循环检测阈值（默认 `60`，2 倍时挂起；负数 = 禁用） |
| `step_timeout` | `string` | 可选 | 单步心跳超时（如 `"10m"`；默认 `"5m"`；`"0"` = 禁用） |
| `language` | `string` | 可选 | 首选响应语言（如 `Chinese`、`English`） |
| `project_doc` | `bool` | 可选 | 向系统提示词注入项目根 `AGENTS.md`（未设置 = 启用） |

### 3.2 AgentModels 子结构

| 字段 | 类型 | 说明 |
|------|------|------|
| `provider` | `string` | LLM 提供商——`providers.yaml` 中定义的 provider 名称 |
| `preferred` | `string` | 首选模型（如 `deepseek-flash`） |
| `fallback` | `string` | 备用模型（如 `deepseek-v4-pro`） |
| `fallback_provider` | `string` | 备用模型所在的 provider；为空 = 同 provider |
| `reasoning_effort` | `string` | Agent 级 reasoning effort 默认值；原样透传（为空 = 沿用 provider 的设置） |

**模型选择优先级：** CLI `--model` flag > Agent manifest `preferred` > provider 的默认模型

**Provider 选择优先级：** CLI `--provider` flag > Agent manifest `models.provider` > `providers.yaml` 的 `default_provider`

没有 `providers.yaml` 时使用内置配置，默认 provider 为 `deepseek`。

### 3.3 instructions.md 格式

纯 Markdown 文件，包含 Agent 的角色定义。内容将作为 LLM 系统提示词的一部分。

**在系统提示词中的顺序：** Agent 的 `instructions.md`、每个 Skill 的正文、匹配的 `synergy` 指令。每个 Skill 正文前都有一行 `Base directory for this skill: <dir>`，Skill 可以据此引用 `SKILL.md` 旁边的文件。

### 3.4 Agent 加载流程

Agent 在项目的 `.rnix/agents/` 和 `~/.config/rnix/agents/` 中查找。

1. **读取 agent.yaml** — 两个目录都有该 Agent 时，项目文件按字段合并到全局文件之上
2. **读取 instructions.md** — 优先用项目中的，没有则用全局的
3. **校验** — `name` 必须非空
4. **加载 Skill** — `skills` 或 `deferred_skills` 中的 Skill 不存在即报错
5. **解析 MCP 服务器** — `mcp` 中的名称未在 `mcp.yaml` 里定义即报错

Agent 不存在时报 `agent directory not found: <name> (searched [...])`。Skill 缺失时报：

```
failed to load skill "x" referenced by agent "y": skill "x" not found (searched [...])
```

### 3.5 SKILL.md 格式

SKILL.md 采用 Agent Skills 行业标准格式：YAML frontmatter + Markdown body。

```markdown
---
name: skill-name
description: >
  做什么、何时使用
allowed-tools: Read Glob Grep
metadata:
  key: value
---

# Markdown Body（程序性知识）

操作指南、工作流描述等内容...
```

**解析规则：**

1. 文件必须以 `---` 开头
2. 两个 `---` 之间为 YAML frontmatter
3. 第二个 `---` 之后为 Markdown body
4. 不以 `---` 开头 → 错误 `"SKILL.md must start with ---"`
5. 缺少结束 `---` → 错误 `"SKILL.md missing closing ---"`

Skill 按目录名查找。目录及其优先级见 [Skill 包管理](/zh/guide/skill-packages)。

### 3.6 SkillManifest 字段

| YAML 键 | 类型 | 是否必需 | 说明 |
|---------|------|---------|------|
| `name` | `string` | 必需 | Skill 名称；应与目录名一致 |
| `description` | `string` | 必需 | Skill 描述。默认 Agent 按 `name` 和 `description` 中的词挑选 Skill |
| `allowed-tools` | `string` 或列表 | 可选 | 工具名，用空格或逗号分隔，或写成 YAML 列表 |
| `metadata` | `map` | 可选 | 任意键值对，Rnix 不使用 |
| `synergy` | 列表 | 可选 | 每项含 `with`（另一个 Skill）和 `instruction`；两个 Skill 都加载时，该指令加入系统提示词 |
| `search_hint` | `string` | 可选 | 供 `ToolSearch` 使用的额外关键词 |

**`allowed-tools` 的处理：**

- 填工具名：`Read`、`Write`、`Edit`、`Glob`、`Grep`、`Bash`、`WebFetch`、`WebSearch` 等。
- 设备路径代表该设备的全部工具：`/dev/fs` 等于 `Read Write Edit Glob Grep`。
- 进程可用的工具是各 Skill 与 Agent 的 `tools` 声明的并集。都没声明时不受限制。
- 不认识的名称会被忽略。声明了工具但一个都认不出时，spawn 失败：

```
agent "x" declares allowed tools [...] but none is a known tool name (use names such as Read, Bash; patterns like Bash(git:*) are not supported)
```

- 默认 Agent 自动挑选的 Skill 不限制它的工具。

### 3.7 渐进式加载策略

| 阶段 | 加载内容 | 用途 |
|------|---------|------|
| 发现 | 仅 YAML frontmatter | 列出 Skill、按意图挑选 Skill、`deferred_skills` |
| 激活 | frontmatter + Markdown body | `skills` 中的 Skill，以及用 `Skill` 工具加载的 Skill |

### 3.8 完整示例

**agent.yaml 示例（`agents/my-analyst/agent.yaml`）：**

```yaml
name: my-analyst
description: "分析代码质量并提出改进建议"
models:
  provider: deepseek
  preferred: deepseek-flash
  fallback: deepseek-v4-pro
skills:
  - code-analysis
```

Skill `code-analysis` 随 Rnix 提供，文件开头如下：

```markdown
---
name: code-analysis
description: >
  Analyze code quality, identify bugs, performance issues and security
  vulnerabilities. Use when the user wants to review code files or
  find problems in source code.
allowed-tools: Read Write Edit Glob Grep Bash
metadata:
  author: rnix
  version: "1.0"
---
```

---
