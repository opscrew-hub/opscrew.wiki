# AI Assistants: Claude Code Plugin, OpenAI Codex Plugin & MCP Server

OpsCrew works both as a standalone CLI and as a deterministic toolset inside **Claude Code**, **OpenAI Codex**, **Claude Desktop**, **Cursor**, and **VS Code (GitHub Copilot)**.

Your AI assistant handles the conversation and reasoning, while OpsCrew's **MCP (Model Context Protocol) server** executes safe, deterministic tools (security scan, priced architecture design, OpenTofu generation, zero-downtime deploy)—with **no extra LLM API key** needed by OpsCrew, and with **human approval required** before every infrastructure change.

---

## Quick Install Across All AI Apps (`npx opscrew mcp install`)

One command detects your installed AI tools, shows the exact config files it will update, and asks once before writing:

```bash
npx opscrew mcp install
```

Target specific clients only:

```bash
npx opscrew mcp install --client claude-code codex cursor vscode
```

---

## Native Plugins (Skills + MCP Tools)

### Claude Code Plugin
```text
/plugin marketplace add opscrew-hub/opscrew
/plugin install opscrew@opscrew
```
- Guide: [OpsCrew in Claude Code](https://docs.opscrew.dev/claude-code-plugin/) · [Plugin README](https://github.com/opscrew-hub/opscrew/tree/main/plugin)

### OpenAI Codex Plugin (Codex CLI & ChatGPT Desktop)
```bash
codex plugin marketplace add opscrew-hub/opscrew
codex plugin add opscrew@opscrew
```
*(Or type `/plugins` inside Codex and select OpsCrew.)*
- Guide: [OpsCrew in Codex](https://docs.opscrew.dev/codex-plugin/)

---

## Supported MCP Clients & Configuration Files

| AI App | Config Updated by `npx opscrew mcp install` | In-Chat Approval Dialogs |
| --- | --- | --- |
| **Claude Code** | Installs the official `opscrew@opscrew` plugin & skills | Yes |
| **Claude Desktop** | `claude_desktop_config.json` (`%APPDATA%\Claude\` on Windows, `~/Library/Application Support/Claude/` on macOS, `~/.config/Claude/` on Linux) | Not documented |
| **OpenAI Codex** (CLI, IDE extension, desktop app) | `~/.codex/config.toml` (plus native plugin in CLI & ChatGPT desktop) | Yes |
| **Cursor** | `~/.cursor/mcp.json` | Yes |
| **VS Code (GitHub Copilot)** | `~/.copilot/mcp-config.json` | Yes (during an active turn) |

Each client launches OpsCrew pinned to your installed version via `npx -y opscrew@<version> mcp` (requires Node.js 22+ on `PATH`).

### Official Documentation
- [OpsCrew in other AI apps (MCP clients)](https://docs.opscrew.dev/mcp-clients/)
- [AI models: Anthropic, OpenAI & compatible gateways](https://docs.opscrew.dev/ai-models/)
