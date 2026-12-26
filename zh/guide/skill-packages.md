# Skill 包管理

安装、搜索、更新和管理来自社区 Registry 的 Skill。Rnix 遵循 [agentskills.io](https://agentskills.io/) 的四路径模型，以实现跨工具 skill 互操作性。

---

## 目录布局与优先级

Rnix 采用 agentskills.io 规范定义的 **双 scope × 双 namespace** 四路径模型：

| 路径 | Scope | Namespace | 用途 | 优先级 | 安装触发器 |
|------|-------|-----------|------|--------|------------|
| `<projectDir>/.rnix/skills/` | project | native | 项目本地 Rnix skill | 1（最高） | `skill install <name>`（在 `.rnix/` 项目内，无 flag） |
| `<projectDir>/.agents/skills/` | project | agents | 项目本地跨工具共享 skill | 2 | `skill install <name> --shared`（在 `.rnix/` 项目内） |
| `~/.config/rnix/skills/` | user | native | 用户全局 Rnix skill | 3 | `skill install <name> -g`；或无项目 + 无 flag |
| `~/.agents/skills/` | user | agents | 用户全局跨工具共享 skill | 4（最低） | `skill install <name> -g --shared` |

> Rnix 自带的 skill（`code-analysis`、`decompose`、`using-rnix`）由 `rnix init` 放到 `~/.config/rnix/skills/`。升级后 daemon 启动时会更新它们，你改过的除外。

### 优先级规则

- **跨 scope**：`project > user`：同名 project skill **完全替代** user skill，不做字段级合并。
- **同 scope**：`native > agents` —— Rnix-native 路径（`~/.config/rnix/skills/`）优先于跨工具 agents 路径（`~/.agents/skills/`）。
- **Shadow 替代**：胜出副本完全替代被 shadow 的副本。被 shadow 的副本**不会**出现在 `skill list` 中；仅通过 stderr 警告提示。

### 项目目录

`<projectDir>` 是从当前目录向上找到的、最近的含 `.rnix/` 的目录。因此在 monorepo 的子目录里工作，也能用到根目录的 skill：

```
~/monorepo/
  .rnix/skills/
    code-analysis/SKILL.md
  packages/
    my-pkg/         ← 在此执行 rnix skill list 能找到 code-analysis
```

查找到用户主目录为止。如果子目录自己有 `.rnix/`，它就是项目目录，不会再用根目录的 skill。不存在的目录会被跳过。

---

## CLI 命令

skill 子命令家族：`install`、`update`、`list`、`search`。前三个操作上面的四个目录；`search` 仅查询远程 Registry。

### skill install

`rnix skill install <name> [name...]` 从社区 Registry（默认 `https://registry.rnix.ai`）获取并解压，写入位置由 flag 决定：

| 条件 | 目标路径 | Scope · Namespace |
|------|---------|-------------------|
| 在 `.rnix/` 项目内，无 flag | `<projectDir>/.rnix/skills/<name>/` | project · native |
| 不在 `.rnix/` 项目内，无 flag | `~/.config/rnix/skills/<name>/` | user · native |
| `-g` / `--global`（任意 cwd） | `~/.config/rnix/skills/<name>/` | user · native |
| 在 `.rnix/` 项目内，`--shared` | `<projectDir>/.agents/skills/<name>/` | project · agents |
| 不在 `.rnix/` 项目内，`--shared` | `~/.agents/skills/<name>/` | user · agents |
| `-g --shared`（任意 cwd） | `~/.agents/skills/<name>/` | user · agents |

两个 flag 是正交的：`-g` 切换 scope（project ↔ user），`--shared` 切换 namespace（native ↔ agents）。多个 skill 写入**同一个**目录：

```bash
rnix skill install code-analysis                     # project/native 或 user/native
rnix skill install code-analysis -g                  # 强制 user/native
rnix skill install code-analysis --shared            # agents namespace
rnix skill install code-analysis pr-reviewer --force # 覆盖已有安装
rnix skill install code-analysis --json              # JSON 输出
```

安装包先在临时目录中解压并检查，损坏的包不会替换掉能用的 skill。已安装的 skill 不会被改动，除非加 `--force`；你在其目录里添加的文件会保留。

### skill update

`rnix skill update [name...]` 升级已安装的社区 skill。更新写回到 skill 所在的**同一 scope**：

```bash
rnix skill update code-analysis              # 单个 skill（写入原始 scope）
rnix skill update code-analysis pr-reviewer  # 多个 skill
rnix skill update                            # 所有 scope 中的所有社区 skill
rnix skill update code-analysis --json       # JSON 输出
```

- `rnix skill update foo` 原地更新按优先级胜出的那份副本。
- Registry 中的版本比已安装的旧时，保留已安装的版本。
- `rnix skill update`（无参数）遍历**所有** scope，原地更新每个社区 skill。
- 不是从 Registry 安装的 skill 不参与批量更新。

### skill list

`rnix skill list` 显示跨四路径的去重视图。输出为 6 列表格：

| 列 | 来源 | 说明 |
|----|------|------|
| `NAME` | SKILL.md frontmatter `name` | Skill 标识符 |
| `VERSION` | `.registry.yaml` | 从 Registry 安装的 skill 的版本 |
| `SOURCE` | `local` / `community` | `community` = 从 Registry 安装；`local` = 其余全部，包括 rnix 自带的和你自己写的 skill |
| `SCOPE` | `project` / `user` | 胜出副本的 scope |
| `NAMESPACE` | `native` / `agents` | 胜出副本的 namespace |
| `DESCRIPTION` | SKILL.md frontmatter `description` | 截断至 40 字符 |

```bash
rnix skill list           # 所有 scope
rnix skill list -p        # 仅 project scope（.rnix/skills + .agents/skills）
rnix skill list -g        # 仅 user scope（~/.config/rnix/skills + ~/.agents/skills）
rnix skill list --json    # JSON 输出（含 diagnostics 节点）
rnix skill list --quiet   # 仅名称，每行一个（用于 shell 管道）
```

`-g` 和 `-p` 互斥。被 shadow 的副本**不会**出现在表格中 —— 每个名称仅显示其胜出副本。

一个 skill 都没有时，会列出扫描过的目录：

```text
[skill] No skills found. Scanned paths:
[skill]   - /home/user/project/.rnix/skills (not-found)
[skill]   - /home/user/project/.agents/skills (existed-but-empty)
[skill]   - /home/user/.config/rnix/skills (existed-but-empty)
[skill]   - /home/user/.agents/skills (not-found)
[skill] Tip: skill search <keyword> to discover more skills.
```

### skill search

`rnix skill search [keyword]` 仅查询远程社区 Registry：

```bash
rnix skill search code           # 搜索关键词 "code"
rnix skill search                # 浏览所有可用 skill
rnix skill search code --json    # JSON 输出
```

---

## 冲突解决与 Shadow 警告

当同一 skill 名称存在于多个路径时，应用 shadow 解析：

### 解析顺序

`project/native > project/agents > user/native > user/agents`

胜出副本**完全替代**被 shadow 的副本 —— 不做字段合并。被 shadow 的副本不在 `skill list` 中显示；而是向 stderr 发出警告：

```text
[skill] warning: shadowed skill "code-analysis": winner=/home/user/project/.rnix/skills/code-analysis (project/native); shadowed=/home/user/.config/rnix/skills/code-analysis (user/native)
```

### 多重 Shadow

如果一个名称存在于 3 或 4 个路径中，每个 shadow 事件各自产生**独立的警告行** —— 不合并。这确保用户可以单独识别每个被 shadow 的来源。

JSON 模式将 shadow 警告放在 `diagnostics.warnings[]` 中：

```json
{
  "skill_name": "code-analysis",
  "winning_path": "/home/user/project/.rnix/skills/code-analysis",
  "winning_scope": "project",
  "winning_ns": "native",
  "shadowed_path": "/home/user/.config/rnix/skills/code-analysis",
  "shadowed_scope": "user",
  "shadowed_ns": "native"
}
```

---

## 宽松验证

Rnix 按照 agentskills.io 规范以宽松验证方式加载 SKILL.md。两级容错：

| 条件 | 行为 | 诊断通道 |
|------|------|---------|
| `name` 与父目录不匹配 | **警告但仍加载** —— 表面问题，内容可用 | `diagnostics.lenient[]` |
| `name` 超过 64 字符 | **警告但仍加载** | `diagnostics.lenient[]` |
| `name` 缺失或为空 | **跳过** —— 无法标识 skill | `diagnostics.skipped[]` |
| `description` 缺失或为空 | **跳过** —— 挑选 skill 需要 description | `diagnostics.skipped[]` |
| YAML frontmatter 不可解析 | **跳过** —— 无可用元数据 | `diagnostics.skipped[]` |

**警告但仍加载**：skill 出现在 `skill list` 中并可由 agent 加载；警告出现在 stderr 或 JSON 输出中。
**跳过**：skill 完全隐藏 —— 不在列表中，不可由 agent 加载。

---

## 信任检查

Project-scope skill（`.rnix/skills/` + `.agents/skills/`）来自仓库 —— 恶意仓库可能通过 SKILL.md 注入 agent 指令。因此 `rnix skill` 命令会给出警告。它**只警告、不阻止**，启动 agent 时也不检查：

| 场景 | 行为 |
|------|------|
| `<projectDir>/.rnix/state/trusted` 存在（普通文件） | 无信任警告；project skill 正常加载 |
| 信任标记文件不存在 | stderr 信任警告（list/install/update）；**skill 仍然加载**（仅警告，不阻塞） |
| CWD 不在 `.rnix/` 项目内（仅 user scope） | 无信任检查（user scope 始终受信任） |

信任标记是 `<projectDir>/.rnix/state/trusted` 处的普通文件。**符号链接会被拒绝**。

### 信任警告格式

```
[skill] warning: untrusted project "/home/user/project": 2 skill root(s) will load — untrusted repo can inject agent instructions. Policy: warn-only (not blocking). To dismiss this warning, run: touch /home/user/project/.rnix/state/trusted (a future 'rnix trust <dir>' command is planned)
```

### 消除选项

- **临时**：`touch <projectDir>/.rnix/state/trusted` —— 本地抑制警告
- **提交到 git**：将 `.rnix/state/trusted` 加入仓库，使所有克隆者受信任
- **按开发者选择加入**：将 `.rnix/state/trusted` 加入 `.gitignore`，每个开发者需自行 `touch`

### 没有 .rnix/ 的项目

标记文件固定放在 `.rnix/state/` 下。只有 `.agents/skills/` 的仓库需要先建目录：`mkdir -p .rnix/state && touch .rnix/state/trusted`。

---

## 跨工具兼容性（agentskills.io）

`agents` namespace 中的 skill（`.agents/skills/` 或 `~/.agents/skills/`）遵循 [agentskills.io](https://agentskills.io/) 标准，使用同一目录的其他工具（如 Cursor 和 OpenCode）也能读取。所以用 `rnix skill install --shared` 安装的 skill 对它们同样可见 —— 一次安装，多客户端使用。

---

## 创建自定义 Skill

在本地创建 skill，无需发布到 registry：

```bash
mkdir -p .rnix/skills/my-custom-skill

cat > .rnix/skills/my-custom-skill/SKILL.md << 'EOF'
---
name: my-custom-skill
description: "My custom analysis workflow"
allowed-tools: Read Glob Grep Bash
metadata:
  version: "0.1.0"
---

# My Custom Skill

## When to Use
When you need to perform custom analysis on Go source files.

## Workflow
1. Find and read the target files with Glob, Grep and Read
2. Run go vet with Bash
3. Compile findings into a report
EOF
```

该 skill 会出现在 `rnix skill list` 中（`VERSION` 为空），agent 可以立即使用。

---

## Spawn 时的 Skill 加载

当 agent 被 spawn 时，skill 通过四路径解析加载：

1. 从 `agent.yaml` 读取 `skills` 列表。默认 agent 没有这个列表，改为挑选与意图匹配的 skill
2. 按优先级在四个目录中查找每个名称；找不到时 spawn 失败
3. 列表中所有 skill 的 `allowed-tools` 加上 agent 自己的 `tools`，就是该进程可用的工具。默认 agent 自动挑选的 skill 不限制它
4. Skill 正文加入系统提示词，后面附上匹配的 `synergy` 指令

权限规则见 [Agent 与 Skill](/zh/guide/agents-and-skills#allowed-tools-权限模型)。

---

## 相关文档

- [Agent 与 Skill](/zh/guide/agents-and-skills) —— Agent 和 SKILL.md 定义格式
- [配置](/zh/guide/configuration) —— Skill 目录路径与配置
- [核心概念](/zh/guide/concepts) —— 渐进式加载策略
- [网络搜索](/zh/guide/web-search) —— 支持网络能力的 skill 使用的 `/dev/web` 设备
