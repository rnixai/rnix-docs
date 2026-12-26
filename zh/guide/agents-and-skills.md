# Agent 与 Skill

Agent 定义"我是谁"（身份、模型偏好），Skill 定义"如何做 X"（程序性知识、工具权限）。这种分离使智能体能力可复用、可组合。

---

## Agent 定义

每个 Agent 存放在 `agents/<name>/` 目录中（全局：`~/.config/rnix/agents/`，项目：`.rnix/agents/`），包含两个文件：

```
agents/code-analyst/
├── agent.yaml        # 身份、模型偏好、Skill 引用
└── instructions.md   # 角色定义（系统提示词）
```

### agent.yaml

```yaml
name: security-reviewer
description: "审查源代码中的安全问题"
models:
  provider: deepseek        # providers.yaml 中的提供商名称
  preferred: deepseek-flash
  fallback: deepseek-v4-pro
skills:
  - code-analysis           # 必须存在于某个 Skill 目录中
mcp:
  - github                  # mcp.yaml 中定义的服务器
max_steps: 50
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `name` | string | 唯一标识符（必填） |
| `description` | string | 人类可读的描述 |
| `models.provider` | string | LLM 提供商名称；留空用默认提供商 |
| `models.preferred` | string | 首选模型；留空用提供商的默认模型 |
| `models.fallback` | string | 首选模型失败时使用的模型 |
| `models.fallback_provider` | string | 备选模型所在的提供商；留空表示同一提供商 |
| `models.reasoning_effort` | string | 推理强度，原样传给提供商 |
| `skills` | []string | 要加载的 Skill；找不到时 Agent 加载失败 |
| `tools` | []string | 在 Skill 的 `allowed-tools` 之外，额外允许使用的工具 |
| `mcp` | []string | `mcp.yaml` 中定义的 MCP 服务器名称 |
| `context_budget` | int | 单步提示词的 token 上限；留空为模型上下文窗口的 90% |
| `max_steps` | int | 推理步数上限（0 = 不限制） |
| `max_tokens` / `max_cost` | int / float | 整个进程的 token 与费用（美元）预算（0 = 不限制） |
| `planning` | bool | Planning 能力：`true`（默认）或 `false` |
| `project_doc` | bool | 是否将项目的 `AGENTS.md` 注入系统提示词：`true`（默认）或 `false` |

全部字段见[参考手册](/zh/reference/agents-skills)。

项目 Agent 与全局 Agent 同名时，按字段合并、项目优先，所以 `.rnix/agents/<name>/agent.yaml` 只需写要改的字段。

内置 Agent 有 `code-analyst`、`orchestrator`、`playwright-demo` 和 `stem`；不带 `--agent` 时使用 `stem`。

### instructions.md

纯 Markdown 文件，包含 Agent 的角色定义，作为 LLM 系统提示词的一部分注入。此文件必须存在，否则 Agent 无法加载。

### AGENTS.md 注入

Spawn 时，Rnix 还会读取项目根目录的 `AGENTS.md` 并加入系统提示词，位置在 **Agent 指令之后、记忆段之前**。这对齐了跨工具的 AGENTS.md 约定。

- **只认 `AGENTS.md`** —— 绝不回退读 `CLAUDE.md`。
- **64 KiB 上限** —— 超出的部分会被截断，末尾附标记。
- **只在 spawn 时读一次** —— 之后修改文件不影响运行中的进程，这样提供商的提示词缓存保持有效。
- **可禁用** —— 在 `agent.yaml` 中设 `project_doc: false`（默认开启）。
- **可以没有** —— 没有 `AGENTS.md` 或读取失败时省略该段，spawn 照常进行。

注入的正文可在 `process-meta.json` 的 `system_prompt` 字段中以 `# Project Instructions (AGENTS.md)` 块的形式看到。细节见 [docs/agents-md-injection.md](https://github.com/rnixai/rnix/blob/main/docs/agents-md-injection.md)。

---

## Skill 定义

Skill 遵循 [agentskills.io](https://agentskills.io/) 标准 —— YAML frontmatter + Markdown 正文，存放在 `SKILL.md` 中。Rnix 在四个位置查找 Skill（项目/用户 × native/agents）：

| 优先级 | 路径 | 范围 | 命名空间 |
|--------|------|------|----------|
| 1（最高） | `<project>/.rnix/skills/<name>/SKILL.md` | project | native |
| 2 | `<project>/.agents/skills/<name>/SKILL.md` | project | agents |
| 3 | `~/.config/rnix/skills/<name>/SKILL.md` | user | native |
| 4（最低） | `~/.agents/skills/<name>/SKILL.md` | user | agents |

解析规则：`project > user`（跨范围），`native > agents`（同范围）。优先级最高的副本**完全替换**所有被遮蔽的副本 —— 不做字段合并。`rnix skill` 命令会在 stderr 对被遮蔽的副本给出警告；它们不会出现在 `skill list` 中。

`<project>` 是从执行命令的目录向上找到的、最近的含 `.rnix/` 的目录。Skill 按**目录名**查找，所以目录名应与 `name` 一致。

### SKILL.md 格式

```markdown
---
name: code-analysis
description: >
  Analyze code quality, identify bugs, performance issues
  and security vulnerabilities.
allowed-tools: Read Write Edit Glob Grep Bash
metadata:
  author: rnix
  version: "1.0"
synergy:
  - with: security-scan      # 另一个 Skill 的名称
    instruction: |
      When combined with security-scan, correlate code quality
      issues with security implications.
---

# Code Analysis

## When to Use
Use this skill when asked to review, analyze, or audit code.

## Workflow
1. 用 Read / Glob / Grep 读取源文件
2. 用 Bash 运行分析工具
3. 生成结构化报告
```

| Frontmatter 字段 | 类型 | 说明 |
|-------------------|------|------|
| `name` | string | 唯一标识符（必填） |
| `description` | string | 做什么、何时使用（必填）。默认 Agent 按 `name` 和 `description` 中的词挑选 Skill |
| `allowed-tools` | string 或列表 | 工具名，用空格或逗号分隔，也可写成 YAML 列表（如 `Read Write Bash`） |
| `metadata` | map | 任意键值对，Rnix 不使用 |
| `synergy` | 列表 | 每项含 `with`（另一个 Skill）和 `instruction`；两个 Skill 都加载时，该指令会加入系统提示词 |
| `search_hint` | string | 供 `ToolSearch` 使用的额外关键词 |

### allowed-tools（权限模型）

`allowed-tools` 列出工具名，如 `Read`、`Write`、`Edit`、`Glob`、`Grep`、`Bash`、`WebFetch`、`WebSearch`。Agent 只能使用其 Skill 和自身 `tools` 字段列出的工具，且逐个授权：`Read` 不放行 `Write`。

```
Agent 加载: [skill-a, skill-b]
  skill-a: Read Grep Bash
  skill-b: Read
  → 允许的工具 = [Bash, Grep, Read]（取并集）
```

- Skill 和 `tools` 都没有声明工具时，Agent 不受限制。
- 不认识的名称会被忽略。声明了工具但**一个都认不出**时，spawn 失败。不支持 `Bash(git:*)` 这类写法。
- 子进程的权限不会超过父进程。`--tools` 和 Compose 节点的 `tools` 字段可以进一步收窄。
- 默认 Agent 自动挑选的 Skill 只增加指令，不限制它能用的工具。运行中用 `Skill` 工具加载则不同：没有限制的进程之后只能用该 Skill 声明的工具。
- CLI 提供商（`claude`、`cursor` 等）使用自己的工具，不受此列表约束。

::: tip 设备路径写法
设备路径写法（`/dev/fs /dev/shell`）仍被接受：一个路径代表该设备的全部工具，例如 `/dev/fs` 等于 `Read Write Edit Glob Grep`。新 Skill 请使用工具名。
:::

---

## 四层能力模型

```
┌──────────────────────────────────────┐
│      Process（运行时实例）              │
│  PID, State, FDTable, DebugChan      │
├──────────────────────────────────────┤
│         Agent（我是谁）                │
│  name, models, context_budget        │
│  instructions.md → 系统提示词         │
├──────────────────────────────────────┤
│     Skill A          Skill B         │
│  allowed-tools:    allowed-tools:    │
│  Read Grep         Read              │
│  Bash              Write             │
├──────────────────────────────────────┤
│      VFS 设备层                       │
│  /dev/fs  /dev/shell  /dev/llm/...   │
│  /mnt/mcp/*  /proc/*                 │
└──────────────────────────────────────┘
```

### 渐进式加载

Skill 的全文在需要时才占用上下文：

| 阶段 | 加载内容 |
|------|---------|
| 发现 | 名称、描述和工具名 |
| 激活 | 完整的 Markdown 正文，加入系统提示词 |

`skills` 中列出的 Skill 在 spawn 时激活。`deferred_skills` 中列出的只告知存在；Agent 运行时用 `ToolSearch` 找到它们，再用 `Skill` 工具加载。

---

## Skill 包管理

从社区 Registry 安装、搜索、更新和列出 Skill，支持多范围管理：

```bash
# 安装：由标志决定写入位置
$ rnix skill install code-analysis          # project/native（项目 .rnix/ 目录中）
$ rnix skill install code-analysis -g       # user/native（~/.config/rnix/skills/）
$ rnix skill install code-analysis --shared # agents 命名空间（.agents/skills/）

# 列表：四路径去重视图
$ rnix skill list              # 所有范围（6 列表格）
$ rnix skill list -p           # 仅项目范围
$ rnix skill list -g           # 仅用户范围
$ rnix skill list --json       # JSON 格式，含 diagnostics 节点
$ rnix skill list --quiet      # 仅名称，每行一个

# 更新：写回到原始范围
$ rnix skill update code-analysis    # 单个 Skill（原始范围）
$ rnix skill update                  # 所有范围的全部社区 Skill

# 搜索：仅查询远程 Registry
$ rnix skill search "security"       # 按关键字搜索
```

关键行为：
- `-g` 和 `-p` 在 `skill list` 中**互斥**
- 更新保留 Skill 的原始范围（不会跨范围迁移）
- 被遮蔽的 Skill 仅以 stderr 警告形式出现，不会出现在 `skill list` 中
- 批量 `skill update` 只处理从 Registry 安装的 Skill
- `skill search` 仅查询远程 Registry

详见 [Skill 包管理](/zh/guide/skill-packages) 获取完整参考：目录规则、信任检查、宽松校验、跨工具兼容性和 JSON 诊断。

---

## 相关文档

- [Skill 包管理](/zh/guide/skill-packages) — 安装/搜索/更新
- [Token 经济](/zh/guide/token-economy) — 声誉与协同
- [自主智能体](/zh/guide/autonomous-agents) — 统一推理与干细胞模式
- [MCP 集成](/zh/guide/mcp-integration) — MCP 服务器配置
- [Agent 与 Skill 参考](/zh/reference/agents-skills) — 完整的 agent.yaml 和 SKILL.md 字段参考
