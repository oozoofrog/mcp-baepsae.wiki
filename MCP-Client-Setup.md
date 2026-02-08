# MCP Client Setup

## Automatic Installation (Recommended)

```bash
bash scripts/install.sh --tool all
```

### Targeting Individual Clients

```bash
bash scripts/install.sh --tool claude-code
bash scripts/install.sh --tool codex-cli
bash scripts/install.sh --tool gemini
```

### Automation Flags

| Flag | Description |
|---|---|
| `--dry-run` | Preview commands without executing |
| `--doctor` | Validate environment and dependencies |
| `--uninstall` | Remove registration from all clients |

### Runtime Options

| Flag | Command | Use Case |
|---|---|---|
| `--runtime node` (default) | `node dist/index.js` | Local source build |
| `--runtime npx` | `npx -y mcp-baepsae@latest` | npm registry, no global install |
| `--runtime bunx` | `bunx mcp-baepsae@latest` | Bun users |
| `--runtime global` | `mcp-baepsae` | After `npm install -g` |

## Client Support Matrix

| Client | Install Path | Script Target | Notes |
|---|---|---|---|
| Claude Code | `claude mcp add` | `--tool claude-code` | Multi-scope via `--claude-scope` |
| Claude Desktop | `claude mcp add --scope user` | `--tool claude-desktop` | User-level registration |
| Codex CLI | `codex mcp add` | `--tool codex-cli` | Also works for Codex Desktop |
| Codex Desktop | Codex CLI MCP config | `--tool codex-desktop` | Shares MCP registry with CLI |
| OpenCode | `~/.config/opencode/opencode.json` | `--tool opencode` | Auto-updated by installer |
| Gemini | `gemini mcp add` | `--tool gemini` | User scope setup |
| Google Antigravity | Gemini-compatible MCP flow | `--tool antigravity` | Uses Gemini MCP command path |
| GitHub Copilot | `copilot` or `gh copilot` | `--tool copilot` | Interactive/session-based |

## Manual Installation

### Using npx (recommended for npm users)

```bash
# Claude Code
claude mcp add baepsae -- npx -y mcp-baepsae@latest

# Codex CLI
codex mcp add baepsae -- npx -y mcp-baepsae@latest

# Gemini CLI
gemini mcp add --scope user --transport stdio baepsae npx -y mcp-baepsae@latest
```

### Using local build

```bash
# Claude Code (project scope)
claude mcp add --scope project \
  --env="BAEPSAE_NATIVE_PATH=/ABS/PATH/native/.build/release/baepsae-native" \
  baepsae -- node /ABS/PATH/dist/index.js

# Codex CLI
codex mcp add baepsae \
  --env BAEPSAE_NATIVE_PATH=/ABS/PATH/native/.build/release/baepsae-native \
  -- node /ABS/PATH/dist/index.js

# Gemini CLI
gemini mcp add --scope user --transport stdio \
  -e BAEPSAE_NATIVE_PATH=/ABS/PATH/native/.build/release/baepsae-native \
  baepsae node /ABS/PATH/dist/index.js
```

> Replace `/ABS/PATH` with your actual project path.

## Quick Setup for LLM Agents

```bash
# Register for all clients (one command)
bash scripts/install.sh --tool all

# Or register directly via npx
claude mcp add baepsae -- npx -y mcp-baepsae@latest
codex mcp add baepsae -- npx -y mcp-baepsae@latest
```
