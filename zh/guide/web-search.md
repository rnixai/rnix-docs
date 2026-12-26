# 网络搜索与抓取

`/dev/web` 设备为智能体提供两个工具：`WebSearch` 搜索网络，`WebFetch` 读取页面。

---

## 概览

```
Agent 进程
    │
    ▼
/dev/web
    ├── WebSearch(query, allowed_domains?, blocked_domains?, max_results?) → Tavily / Exa / SearXNG
    └── WebFetch(url, prompt?) → Markdown
```

`WebFetch` 无需配置即可使用，`WebSearch` 需要一个搜索后端。

这两个工具按需加载：智能体先看到名称，首次使用前通过 `ToolSearch` 加载完整定义。CLI 提供商（`claude-cli`、`codex-cli` 等）使用各自 CLI 的网络工具。

---

## 快速开始

设置一个环境变量，Rnix 就会选用对应的后端：

| 后端 | 环境变量 | 备注 |
|------|---------|------|
| **Tavily** | `TAVILY_API_KEY` | 免费套餐见 [tavily.com](https://tavily.com) |
| **Exa** | `EXA_API_KEY` | 在 [exa.ai](https://exa.ai) 获取 key |
| **SearXNG** | `RNIX_SEARCH_URL` | 自托管，例如 `http://localhost:8888` |

同时设置多个时的**优先级**：`TAVILY_API_KEY > EXA_API_KEY > RNIX_SEARCH_URL`

变量可以写在项目的 `.env` 文件中，也可以在 daemon 的环境中。后端在项目首次搜索时选定，之后不再改变，因此修改后要运行 `rnix daemon stop`。daemon 日志会显示选用结果：

```
[web] search backend auto-detected: tavily
```

---

## 显式配置：`web-search.yaml`

要在多个后端中选择或设置选项时，创建以下文件之一：

1. `<project>/.rnix/web-search.yaml`（项目级，优先）
2. `~/.config/rnix/web-search.yaml`（全局）

```yaml
version: "1"
default_backend: tavily
backends:
  - name: tavily
    driver: tavily
    api_key_env: TAVILY_API_KEY
    max_results: 5
    search_depth: basic            # basic | advanced

  - name: exa
    driver: exa
    api_key_env: EXA_API_KEY
    num_results: 5

  - name: local-searxng
    driver: searxng
    base_url: http://localhost:8888
```

- 项目文件取代全局文件，两者不合并。
- 不要把 key 写进文件。`api_key_env` 指定变量名，先从项目的 `.env` 文件查找，再查 daemon 的环境。
- 所有搜索都使用 `default_backend`。它不可用时（例如缺少 key），使用按名称排序的第一个可用后端。
- 文件有错误时，daemon 记录警告并回退到环境变量。

---

## 后端行为

### Tavily

- **搜索深度**：`basic` 或 `advanced`
- **域名过滤**：由 Tavily 执行

### Exa

- **域名过滤**：由 Exa 执行

### SearXNG

- **隐私**：自托管，不需要第三方 API key
- **域名过滤**：`allowed_domains` 转成查询中的 `site:` 操作符；`blocked_domains` 的结果在返回后剔除，要求主机名完全一致，不包括子域名

---

## 域名过滤

`WebSearch` 接受 `allowed_domains` 和 `blocked_domains`，以及 1 到 20 的 `max_results`（默认 5）：

```json
{
  "query": "Go concurrency patterns",
  "allowed_domains": ["go.dev", "pkg.go.dev"],
  "max_results": 10
}
```

---

## 抓取页面

`WebFetch` 下载页面并以 Markdown 返回。

- `http://` 地址会先尝试 HTTPS。
- 页面重定向到其他域名时，只报告该重定向而不跟随，智能体可以再抓取新地址。
- 每次抓取最长 30 秒。结果缓存 15 分钟，过长的页面在 100,000 字符处截断。
- 带 `prompt` 时，由默认提供商的默认模型从页面中提取所需信息。默认提供商是 CLI 提供商时，直接返回页面内容。
- 遵从 daemon 环境中的 `HTTPS_PROXY`、`HTTP_PROXY` 和 `NO_PROXY`，搜索也一样。

### 本机与内网地址

`WebFetch` 拒绝连接本机和内网（错误码 `PERMISSION`），经重定向或经域名解析到这类地址也一样。如果智能体需要读取你自己网络中的页面，在全局 `~/.config/rnix/config.yaml` 中放行并重启 daemon：

```yaml
web:
  allow_private_network: true
```

`169.254.169.254` 这类链路本地地址始终拒绝。项目无法修改该设置。使用本机地址的 SearXNG 后端不需要它。

---

## 错误处理

| 症状 | 修复方法 |
|------|---------|
| `web_search backend not configured` | 设置三个环境变量之一，或编写 `web-search.yaml` |
| `tavily: HTTP 401` / `exa: HTTP 401` | API key 无效或已撤销 |
| `tavily: HTTP 429` | 达到速率限制——等待或升级 |
| daemon 日志中的 `[web] backend X skipped: missing API key (set …)` | `web-search.yaml` 列出了后端 X，但其 `api_key_env` 指定的变量未设置 |
| `WebFetch` 以 `PERMISSION` 失败 | 地址是本机或内网地址（见上文），或站点返回了 401、402、403 |

错误作为工具调用的结果返回给智能体，由它决定重试或换一种方式。

---

## 在 Skill 中使用网络工具

在 Skill 的 `allowed-tools` 中列出工具：

```yaml
---
name: web-research
description: "搜索网络获取技术信息"
allowed-tools: WebSearch WebFetch Read
---
```

`/dev/web` 代表这两个网络工具。如果智能体的 Skill 都没有声明任何工具，它同样可以使用它们。

---

## 追踪网络操作

```bash
rnix strace <pid>
```

每次调用网络工具都会显示为对 `/dev/web` 的操作，附带耗时和错误。

---

## 相关文档

- [配置](/zh/guide/configuration) — 所有配置文件
- [核心概念](/zh/guide/concepts) — VFS 设备模型
- [LLM 提供商](/zh/guide/llm-providers) — 提供商配置
