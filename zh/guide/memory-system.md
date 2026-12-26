# 记忆系统

Rnix 提供持久化记忆子系统，让智能体跨会话保留知识：提交重要事实、之后召回，并维护用户画像。

---

## 架构

记忆分两个作用域，另有一份用户画像。`<数据目录>` 默认为 `~/.local/share/rnix`（见[配置指南](/zh/guide/configuration)）。

| 目标 | 内容 | 文件 |
|------|------|------|
| `memory` | 当前项目的知识 | `<数据目录>/projects/<project-id>/memory/MEMORY.md` |
| `global_memory` | 所有项目共用的知识 | `~/.config/rnix/memory/MEMORY.md` |
| `user` | 用户画像，按项目保存 | `<数据目录>/projects/<project-id>/memory/USER.md` |

这些文件是纯文本，每个条目以 `§` 开头。

### 内核组件

| 组件 | 位置 | 职责 |
|------|------|------|
| `MemoryStore` | `kernel/memory/store.go` | 各目标的统一 API，含内容扫描 |
| `FileMemoryProvider` | `kernel/memory/provider.go` | 基于文件的存储 |
| `RecallIndex` | `kernel/memory/recall.go` | 历史会话和记忆条目的关键词索引 |
| `WritebackWorker` | `kernel/memory/writeback.go` | 从已完成的进程中提取知识 |
| `ScanContent` | `kernel/memory/scanner.go` | 写入前的内容扫描 |

### 注入提示词

进程启动时，全局记忆、项目记忆和用户画像会加入它的系统提示词。提示词从此固定：之后写入的条目（包括进程自己写的）只有之后启动的进程才能看到。

---

## VFS 设备

记忆子系统暴露三个 VFS 设备，各对应一个工具：

### /dev/memory/commit

工具 `MemoryCommit`。读写知识条目：

| 操作 | 说明 |
|------|------|
| `add` | 追加新知识条目 |
| `replace` | 把现有条目（`old`，精确匹配）替换为新内容（`new`） |
| `remove` | 删除条目（`old`，精确匹配） |
| `snapshot` | 读取所有当前条目 |
| `capacity` | 查看已用和最大字符数 |

**双作用域：** `target` 设为 `"memory"`（项目级，默认）或 `"global_memory"`（全局级）。

**请求示例：**

```json
{
  "action": "add",
  "target": "memory",
  "content": "API 使用 JWT 认证，RS256 签名"
}
```

达到字符上限后，`add` 会返回错误；需要先替换或删除一些条目。

### /dev/memory/recall

工具 `MemoryRecall`。搜索历史会话和记忆条目。只读。

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `query` | `string` | — | 搜索关键词 |
| `max_results` | `int` | `20` | 最大结果数 |
| `summarize` | `bool` | `false` | 由 LLM 浓缩结果（需要启用 writeback） |

条目必须包含全部查询词才算匹配，因此关键词要少而具体。结果按时间从新到旧排列，覆盖所有项目。

**请求示例：**

```json
{
  "query": "认证 RS256",
  "max_results": 10,
  "summarize": true
}
```

### /dev/memory/profile

工具 `MemoryProfile`。管理用户画像（角色、偏好、专业领域）。操作与 `/dev/memory/commit` 相同，但没有 `target`。

**请求示例：**

```json
{
  "action": "add",
  "content": "用户偏好简洁的英文代码注释"
}
```

---

## 安全扫描

记忆会注入之后进程的提示词，因此新内容在保存前要经过 `ScanContent()` 扫描。扫描器会拒绝包含以下内容的写入：

- 隐藏的 Unicode 字符或控制字符
- 提示词注入语句，例如要求忽略之前的指令
- 试图改变智能体角色的语句
- 向外发送密钥或读取 `.env` 文件的命令

被拒绝的写入会返回包含原因的错误。

::: warning
不要在记忆中保存 API key 或密码：条目以纯文本保存，并作为提示词的一部分发送给 LLM 提供商。
:::

---

## Writeback

进程完成后，Rnix 在后台从对话中提取有用的知识，存入项目记忆或全局记忆。只有满足以下条件的进程才会触发：

- 成功完成（`writeback.require_success`），并且
- 至少有 5 个调用工具的步骤（`writeback.trigger_threshold`）。

每个进程最多由 LLM 提取 5 个条目。Writeback 不会推迟进程结束。

---

## MEMORY.md 作为 Recall 数据源

`MEMORY.md` 中的条目可以与历史会话一起通过 `/dev/memory/recall` 搜到：

- **提交时** — 每次经 `/dev/memory/commit` 写入都会立即更新共享索引，其他进程无需重启即可召回该条目。
- **daemon 启动时** — daemon 读取每个 `MEMORY.md`，在索引中重建其条目。索引就绪之前，查询会返回错误，提示稍后重试。

用户画像（`USER.md`）不进索引，只出现在系统提示词中。

---

## 配置

记忆设置写在全局 `~/.config/rnix/config.yaml` 的 `memory` 一节，修改后需要重启 daemon。以下均为默认值：

```yaml
memory:
  enabled: true
  store:
    memory_char_limit: 4096   # 每个 MEMORY.md
    user_char_limit: 2048     # USER.md
  writeback:
    enabled: true
    model: ""                 # 空 = 提供商默认模型
    trigger_threshold: 5
    require_success: true
  recall:
    enabled: true
    max_results: 20
  user_profile:
    enabled: true
  inject:
    order: global_first       # 或 project_first
  skills:
    dynamic_manage: false     # true 启用 /dev/skills/manage
```

---

## 相关文档

- [VFS 路径规范](/zh/reference/vfs) — 设备路径详情
- [配置指南](/zh/guide/configuration) — 配置文件
- [自主智能体](/zh/guide/autonomous-agents) — 智能体如何使用记忆
