# Web Search & Fetch

The `/dev/web` device gives agents two tools: `WebSearch` searches the web and `WebFetch` reads a page.

---

## Overview

```
Agent Process
    │
    ▼
/dev/web
    ├── WebSearch(query, allowed_domains?, blocked_domains?, max_results?) → Tavily / Exa / SearXNG
    └── WebFetch(url, prompt?) → Markdown
```

`WebFetch` works without configuration. `WebSearch` needs a search backend.

Both tools are loaded on demand: the agent sees their names and loads the full definition with `ToolSearch` before the first use. CLI providers (`claude-cli`, `codex-cli`, …) use the web tools of their own CLI instead.

---

## Quick Start

Set one environment variable, and Rnix picks the backend:

| Backend | Env Var | Notes |
|---------|---------|-------|
| **Tavily** | `TAVILY_API_KEY` | Free tier at [tavily.com](https://tavily.com) |
| **Exa** | `EXA_API_KEY` | Key from [exa.ai](https://exa.ai) |
| **SearXNG** | `RNIX_SEARCH_URL` | Self-hosted, e.g. `http://localhost:8888` |

**Priority** when several are set: `TAVILY_API_KEY > EXA_API_KEY > RNIX_SEARCH_URL`

The variables can be in the project's `.env` file or in the environment of the daemon. The backend is chosen when a project first searches and then kept, so run `rnix daemon stop` after a change. The daemon log shows the choice:

```
[web] search backend auto-detected: tavily
```

---

## Explicit Configuration: `web-search.yaml`

To choose among several backends or set their options, create one of:

1. `<project>/.rnix/web-search.yaml` (project, takes priority)
2. `~/.config/rnix/web-search.yaml` (global)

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

- The project file replaces the global file; the two are not merged.
- Never put keys into the file. `api_key_env` names the variable, which is looked up in the project's `.env` files first and then in the environment of the daemon.
- All searches use `default_backend`. If it cannot be used, for example because its key is missing, the first usable backend in alphabetical order is used.
- If the file has an error, the daemon logs a warning and falls back to the environment variables.

---

## Backend Behavior

### Tavily

- **Search depth**: `basic` or `advanced`
- **Domain filters**: applied by Tavily

### Exa

- **Domain filters**: applied by Exa

### SearXNG

- **Privacy**: self-hosted, no third-party API key
- **Domain filters**: `allowed_domains` become `site:` operators in the query; results from `blocked_domains` are removed afterwards. A blocked domain must match the host name exactly; subdomains are not included

---

## Domain Filters

`WebSearch` accepts `allowed_domains` and `blocked_domains`, and `max_results` from 1 to 20 (default 5):

```json
{
  "query": "Go concurrency patterns",
  "allowed_domains": ["go.dev", "pkg.go.dev"],
  "max_results": 10
}
```

---

## Fetching Pages

`WebFetch` downloads a page and returns it as Markdown.

- `http://` addresses are tried over HTTPS first.
- If the page redirects to another domain, the redirect is reported instead of followed. The agent can then fetch the new address.
- A fetch may take up to 30 seconds. Results are cached for 15 minutes, and long pages are cut at 100,000 characters.
- With `prompt`, the default model of the default provider extracts the requested information from the page. If the default provider is a CLI provider, the page itself is returned.
- `HTTPS_PROXY`, `HTTP_PROXY` and `NO_PROXY` in the environment of the daemon are respected, also for searches.

### Local and Private Addresses

`WebFetch` refuses to connect to the local machine and to private networks (error code `PERMISSION`), including through redirects and host names that resolve to such addresses. If agents need to read pages on your own network, allow it in the global `~/.config/rnix/config.yaml` and restart the daemon:

```yaml
web:
  allow_private_network: true
```

Link-local addresses such as `169.254.169.254` stay blocked. A project cannot change this setting. A SearXNG backend on a local address works without it.

---

## Error Handling

| Symptom | Fix |
|---------|-----|
| `web_search backend not configured` | Set one of the three variables, or write `web-search.yaml` |
| `tavily: HTTP 401` / `exa: HTTP 401` | The API key is invalid or revoked |
| `tavily: HTTP 429` | Rate limit reached — wait or upgrade |
| `[web] backend X skipped: missing API key (set …)` in the daemon log | `web-search.yaml` lists backend X, but the variable in its `api_key_env` is not set |
| `WebFetch` fails with `PERMISSION` | The address is local or private (see above), or the site answered 401, 402 or 403 |

Errors are returned to the agent as the result of the tool call, so it can retry or try another way.

---

## Using Web Tools in Skills

List the tools in the skill's `allowed-tools`:

```yaml
---
name: web-research
description: "Search the web for technical information"
allowed-tools: WebSearch WebFetch Read
---
```

`/dev/web` stands for both web tools. An agent whose skills declare no tools at all may use them too.

---

## stracing Web Operations

```bash
rnix strace <pid>
```

Each call of a web tool shows up as operations on `/dev/web`, with duration and any error.

---

## Related Documentation

- [Configuration](/guide/configuration) — All configuration files
- [Core Concepts](/guide/concepts) — VFS device model
- [LLM Providers](/guide/llm-providers) — Provider configuration
