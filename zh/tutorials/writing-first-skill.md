# 教程 1：编写第一个 Skill

本教程带你从零创建一个 Rnix Skill 和引用它的 Agent，然后执行它观察完整的运行流程。

---

## 前置条件

- Rnix 已安装并可运行（参考 [快速上手指南](/zh/guide/quick-start)）
- 已配置 LLM 提供商（本教程使用 DeepSeek——参见 [LLM 提供商](/zh/guide/llm-providers)）
- 对 Rnix 的进程、VFS、Skill 概念有基本了解（参考 [核心概念文档](/zh/guide/concepts)）

---

## 你将学到什么

1. Skill 的文件结构和 `SKILL.md` 编写规范
2. Agent 如何引用 Skill 获得能力
3. 如何运行 Agent 并观察 Skill 的执行过程

---

## 步骤零：搭建示例项目

所有教程使用同一个示例项目。创建一次，教程 1–4 复用。

```bash
mkdir rnix-tutorial && cd rnix-tutorial
rnix init
```

在 `.rnix/providers.yaml` 中配置 LLM 提供商：

```yaml
version: "1"
default_provider: deepseek

providers:
  - name: deepseek
    driver: openai
    base_url: https://api.deepseek.com
    api_key_env: DEEPSEEK_API_KEY
    default_model: deepseek-flash
```

创建示例源码文件供智能体分析：

```bash
mkdir -p src
cat > src/server.go << 'EOF'
package main

import (
    "fmt"
    "net/http"
    "os/exec"
)

func handler(w http.ResponseWriter, r *http.Request) {
    name := r.URL.Query().Get("name")
    fmt.Fprintf(w, "Hello, %s!", name)
}

func runCommand(w http.ResponseWriter, r *http.Request) {
    cmd := r.URL.Query().Get("cmd")
    out, _ := exec.Command("sh", "-c", cmd).Output()
    w.Write(out)
}

func main() {
    http.HandleFunc("/hello", handler)
    http.HandleFunc("/run", runCommand)
    http.ListenAndServe(":8080", nil)
}
EOF
```

确保环境变量已设置：

```bash
export DEEPSEEK_API_KEY="your-key-here"
```

---

## 步骤一：创建 SKILL.md

Skill 是 Rnix 中的"程序性知识"——它告诉智能体**如何做某件事**。每个 Skill 是一个目录，核心文件是 `SKILL.md`。

### 创建 Skill 目录

在项目的 `.rnix/skills/` 目录下创建一个新的 Skill 目录：

```bash
mkdir -p .rnix/skills/code-summarizer
```

### 编写 SKILL.md

创建 `.rnix/skills/code-summarizer/SKILL.md`，内容如下：

```markdown
---
name: code-summarizer
description: >
  读取源代码文件并生成简明摘要。用于快速了解代码文件的功能和结构。
allowed-tools: Read Glob Grep
metadata:
  author: my-team
  version: "1.0"
---

# Code Summarizer

## 何时使用

当用户需要快速了解一个代码文件的功能、结构和关键接口时使用此 Skill。

## 工作流程

1. 用 Read 读取用户指定的源代码文件
2. 分析代码结构：包名、导入、导出类型、函数签名
3. 生成简明摘要，包含文件用途、核心类型和关键函数

## 工具使用指南

- **Read**：读取用户指定的文件，获取完整源码
- **Glob** 和 **Grep**：需要更多上下文时，查找同目录的相关文件

## 输出格式

摘要应包含以下部分：
- **文件用途**：一句话描述文件的核心职责
- **核心类型**：列出主要的 struct/interface 及其用途
- **关键函数**：列出重要的导出函数及其签名
- **依赖关系**：列出主要的外部包依赖
```

### SKILL.md 结构解析

`SKILL.md` 由两部分组成：

**Frontmatter（YAML 头部）**：

| 字段 | 说明 |
|------|------|
| `name` | Skill 的唯一标识名，与目录名一致 |
| `description` | 做什么、何时使用（必填） |
| `allowed-tools` | Skill 需要的工具，用空格分隔 |
| `metadata` | 作者、版本等自由填写的信息，Rnix 不使用 |

**Body（Markdown 正文）**：Skill 的详细指令，在激活阶段注入智能体的系统提示词。

### allowed-tools 与 VFS 路径映射

`allowed-tools` 字段决定带有此 Skill 的智能体可以使用哪些工具。有多个 Skill 时，可以使用它们各自声明的全部工具。每个工具背后是一个 VFS 设备：

| 工具 | VFS 设备 | 能力 |
|------|----------|------|
| `Read`、`Glob`、`Grep` | `/dev/fs` | 读取和搜索文件 |
| `Write`、`Edit` | `/dev/fs` | 修改文件 |
| `Bash` | `/dev/shell` | 执行 Shell 命令 |

我们的 `code-summarizer` 只需要读取文件，所以只声明了 `Read`、`Glob` 和 `Grep`。调用 `Write` 或 `Bash` 会被拒绝。

### 渐进式加载策略

Rnix 分两阶段加载 Skill 以节省 token：

1. **发现阶段** — 只读取 frontmatter，用于列出 Skill 和判断它是否匹配任务
2. **激活阶段** — 读取完整 body，加入系统提示词

在 `agent.yaml` 中列出 Skill 的智能体（如下一步创建的）总会激活它。默认智能体则按 `name` 和 `description` 中的词挑选 Skill，所以 `description` 要写准确。

---

## 步骤二：创建引用 Skill 的 Agent

Agent 是"身份定义"——它定义了智能体的角色、使用的模型和引用的 Skill。

### 创建 Agent 目录

```bash
mkdir -p .rnix/agents/summarizer
```

### 编写 agent.yaml

创建 `.rnix/agents/summarizer/agent.yaml`：

```yaml
name: summarizer
description: "读取代码文件并生成结构化摘要的智能体"
models:
  provider: deepseek
  preferred: deepseek-flash
skills:
  - code-summarizer
```

**字段说明：**

| 字段 | 说明 |
|------|------|
| `name` | Agent 的唯一标识名 |
| `description` | Agent 的简短描述 |
| `models.provider` | LLM 提供者（`providers.yaml` 中 provider 的 `name`） |
| `models.preferred` | 首选模型 |
| `models.fallback` | 降级模型（可选） |
| `skills` | 引用的 Skill 列表（Skill 的目录名） |

### 编写 instructions.md

创建 `.rnix/agents/summarizer/instructions.md`——Agent 的系统提示词：

```markdown
# Summarizer Agent

你是一个代码摘要生成专家。你的职责是读取用户指定的代码文件，生成结构化的摘要报告。

## 工作原则

- 摘要应简明扼要，一个文件的摘要不超过 200 字
- 重点关注导出的类型和函数（公共 API）
- 如果文件过长（> 500 行），先概述整体结构再详述重点部分
- 使用中文输出摘要
```

### 四层能力模型

此时你已经搭建了 Rnix 的能力层次结构：

```
Process（运行时实例）
  └── Agent（身份：summarizer）
        └── Skill（能力：code-summarizer）
              └── Tools（Read、Glob、Grep → /dev/fs）
```

- **Process** 是运行时实例——每次 `rnix -i` 创建一个
- **Agent** 定义了"我是谁"——角色、模型偏好
- **Skill** 定义了"我能做什么"——知识和工具权限
- **Tools** 通过 VFS 设备完成实际操作

---

## 步骤三：运行 Skill

### 启动智能体

使用 `--agent` 标志指定刚创建的 Agent：

```bash
rnix -i "总结 src/server.go 的代码结构" --agent=summarizer
```

你将看到类似以下的输出（智能体的回答会有所不同）：

```
[kernel] spawning PID 1 (uuid: …5b2c9e, deepseek/deepseek-flash)...
[agent/1] step 1: /dev/fs → package main  import (     "fmt"     "net/http"     "os/exec...
══ Result ══════════════════════════════════════════════════════════════════════
  ## 摘要: src/server.go

  **文件用途:** 提供两个端点的 HTTP 服务器：问候和执行命令。

  **关键函数:**
  - handler(w, r) — 处理 /hello 请求，读取查询参数 name
  - runCommand(w, r) — 处理 /run 请求，执行 Shell 命令
  - main() — 注册处理函数，在 :8080 启动服务器
════════════════════════════════════════════════════════════════════════════════
[kernel] PID 1 exited(0) | deepseek/deepseek-flash | tokens: 1240 | elapsed: 3.2s
```

每次工具调用显示为一个步骤。最后一行是退出码、提供商与模型、token 数和耗时。

### 查看进程状态

智能体运行期间，用 `rnix ps` 可以在进程列表中看到它。加 `-a` 会包括已结束的进程：

```bash
rnix ps -a
```

输出示例：

```
  PID   UUID      STATE       SKILL                     TOKENS   ACTIVE           ELAPSED
─────   ───────   ─────────   ───────────────   ──────────────   ─────────────   ────────
    1   …5b2c9e   dead        code-summarizer            1,240   —                   3.2s

0 active, 1 dead, 1 total
```

进程结束约一分钟后 PID 会被释放，显示为 `—`。UUID 不变。

### 使用 strace 查看 Syscall 追踪

`rnix strace` 显示智能体的系统调用，如 Open、Read、Write。进程运行时实时跟踪，结束后显示记录下来的调用：

```bash
rnix strace 1
```

输出示例（有删减）：

```
[  0.001s] CtxAlloc(size=0) → 1    0µs
[  0.001s] Open(flags=2, path="/dev/llm/deepseek") → 3    12µs  ← LLM call
[  0.002s] ConfigResolve(provider=deepseek [agent], model=deepseek-flash [agent])    0µs
[  0.002s] Spawn(agent="summarizer", allowed_devices=[/dev/fs], intent="总结 src/server.go 的代码结构", skills=[code-summarizer]) → 1    1ms
[  1.410s] Write(fd=3, model="deepseek-flash", reasoning_effort="", size=5120) → <nil>    1.40s  ← slow op
[  1.415s] Open(flags=0, path="/dev/fs/src/server.go") → 4    20µs
[  1.415s] Read(fd=4, length=1048576) → 500    90µs
[  1.415s] Close(fd=4) → <nil>    1µs
[  3.190s] Write(fd=3, model="deepseek-flash", reasoning_effort="", size=6010) → <nil>    1.77s  ← slow op
```

从输出可以看到：
1. LLM 也是设备：`/dev/llm/deepseek` 只打开一次，之后一直用 fd 3
2. `ConfigResolve` 显示使用的提供商和模型，以及由谁决定——这里是 agent
3. `Spawn` 列出进程的 Skill 和其工具背后的设备
4. 第一次对 fd 3 的 Write 把请求发给 LLM 并等待回答。LLM 要求读取目标文件，于是通过 `/dev/fs` 读取；第二次 Write 把文件内容发回给 LLM
5. 读取文件的 Read 返回的是**字节数**，不是文件内容

---

## 完整可运行示例

### 文件清单

创建以下文件结构：

```
.rnix/
├── agents/
│   └── summarizer/
│       ├── agent.yaml
│       └── instructions.md
└── skills/
    └── code-summarizer/
        └── SKILL.md
```

**`.rnix/skills/code-summarizer/SKILL.md`**：

```markdown
---
name: code-summarizer
description: >
  读取源代码文件并生成简明摘要。用于快速了解代码文件的功能和结构。
allowed-tools: Read Glob Grep
metadata:
  author: my-team
  version: "1.0"
---

# Code Summarizer

## 何时使用

当用户需要快速了解一个代码文件的功能、结构和关键接口时使用此 Skill。

## 工作流程

1. 用 Read 读取用户指定的源代码文件
2. 分析代码结构：包名、导入、导出类型、函数签名
3. 生成简明摘要

## 工具使用指南

用 Read 读取目标文件，用 Glob 和 Grep 查找相关文件。

## 输出格式

- **文件用途**：一句话描述
- **核心类型**：主要 struct/interface
- **关键函数**：重要的导出函数签名
```

**`.rnix/agents/summarizer/agent.yaml`**：

```yaml
name: summarizer
description: "读取代码文件并生成结构化摘要的智能体"
models:
  provider: deepseek
  preferred: deepseek-flash
skills:
  - code-summarizer
```

**`.rnix/agents/summarizer/instructions.md`**：

```markdown
# Summarizer Agent

你是一个代码摘要生成专家。读取用户指定的代码文件，生成结构化的摘要报告。

- 摘要简明扼要，不超过 200 字
- 重点关注导出的类型和函数
- 使用中文输出
```

### 运行命令

```bash
rnix -i "总结 src/server.go 的代码结构" --agent=summarizer
```

### 预期输出

智能体读取 `src/server.go`，输出结构化的代码摘要报告。

---

## 常见问题与排错

### Skill 找不到

**症状：** 进程没有启动，错误信息包含 `failed to load skill "code-summarizer" referenced by agent "summarizer"` 和搜索过的目录

**原因：** Skill 目录中没有这个名称的目录，或其中的 `SKILL.md` 无效。

**解决：** 确认 `.rnix/skills/code-summarizer/SKILL.md` 存在，且目录名与 `agent.yaml` 的 `skills` 一致。`rnix skill list` 会列出 Rnix 找到的 Skill，并对无效的给出警告。

### Agent 加载失败

**症状：** 报错 `agent directory not found: summarizer`

**原因：** Agent 目录名与 `--agent=summarizer` 参数不匹配，或当前不在项目目录内。

**解决：** 确认目录为 `.rnix/agents/summarizer/`，且同时包含 `agent.yaml` 和 `instructions.md`。

### 工具不被允许

**症状：** 智能体报告或 `rnix strace` 显示 `permission denied: tool "Bash" is not in this process's allowed tools [Glob Grep Read]`

**原因：** 智能体尝试使用的工具没有被它的任何 Skill 声明。

**解决：** 确实需要该工具时，把它加到 `SKILL.md` 的 `allowed-tools`。详见 [教程 2：调试第一个 bug](debugging-first-bug.md)。

### 没有可识别的工具

**症状：** 进程没有启动，错误信息包含 `declares allowed tools [...] but none is a known tool name`

**原因：** `allowed-tools` 中的名称全部写错或不存在。

**解决：** 使用准确的工具名，如 `Read`、`Grep`、`Bash`。

### SKILL.md 格式错误

**症状：** 报错 `SKILL.md must start with ---`、`SKILL.md missing closing ---` 或 YAML 解析错误

**原因：** Frontmatter 格式不正确（缺少 `---` 分隔符、缩进错误等）。

**解决：** 确认 SKILL.md 开头的 frontmatter 由两行 `---` 包裹，且 YAML 语法正确。

---

## 下一步

- [教程 2：调试第一个 bug](debugging-first-bug.md) — 学习使用 strace 定位和修复问题
- [教程 3：组合多智能体工作流](composing-multi-agent-workflow.md) — 学习用 Compose 编排多个智能体协作

## 相关文档

- [核心概念：Skill](/zh/guide/concepts) — Skill 的概念模型和四层能力架构
- [参考手册：Agent 和 Skill 清单](/zh/reference/agents-skills) — agent.yaml 和 SKILL.md 的完整字段说明
