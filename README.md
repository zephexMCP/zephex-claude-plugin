# Zephex for Claude Code

[Zephex](https://zephex.dev) grounds AI coding agents in **your live repository** so they stop guessing routes, inventing files, and hallucinating APIs.

This plugin connects Claude Code to Zephex’s **hosted remote MCP** at `https://zephex.dev/mcp` — same model as the [Context7](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/context7) official plugin (HTTP MCP, no local server process to babysit).

## What you get (10 tools)

| Tool | Purpose |
|------|---------|
| `get_project_context` | Stack, scripts, auth, deploy topics |
| `find_code` | Ranked code search |
| `read_code` | AST symbol / file / outline reads |
| `explain_architecture` | Wiring map (deep + Mermaid) |
| `check_package` | Registry / upgrade / supply-chain security |
| `check_test` | Test Pulse — run, failures, fix prompts |
| `audit_headers` | Live HTTPS security grade |
| `project_memory` | Remember / recall project facts |
| `keep_thinking` | Structured multi-step reasoning |
| `Zephex_dev_info` | Expert playbooks (not private code) |

## Recommended stack

- **Context7** — up-to-date *library* docs  
- **GitHub MCP** — PRs / issues / Actions  
- **Zephex** — *your* repo context + package safety + tests  

## API key

1. Create a free key at [zephex.dev/dashboard/api-keys](https://zephex.dev/dashboard/api-keys) (555 requests/month on free).  
2. Export before launching Claude Code:

```bash
export ZEPHEX_API_KEY="mcp_…"
```

3. Restart Claude Code so the plugin MCP config picks up the env var.

## Other surfaces (same account)

| Surface | Link |
|---------|------|
| Hosted MCP (any editor) | https://zephex.dev/mcp |
| Terminal CLI | https://github.com/zephexMCP/zephex-cli |
| Web terminal | https://github.com/zephexMCP/zephex-web-terminal |
| Agent skill | https://github.com/zephexMCP/agent-skills |
| Product overview | https://github.com/zephexMCP/zephex-MCPs |
| Tools catalog | https://github.com/zephexMCP/zephex-tools |
| llms.txt | https://zephex.dev/llms.txt |

## Install (Claude Code marketplace)

When listed in the official directory:

```text
/plugin install zephex@claude-plugins-official
```

Until then, configure MCP manually or via `npx zephex setup --claude`.

---

Maintained by [Zephex](https://zephex.dev). Public discovery docs: [zephexMCP/zephex-MCPs](https://github.com/zephexMCP/zephex-MCPs).
