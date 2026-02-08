# MCP-Client-Einrichtung

## Automatische Installation (empfohlen)

```bash
bash scripts/install.sh --tool all
```

### Einzelne Clients auswählen

```bash
bash scripts/install.sh --tool claude-code
bash scripts/install.sh --tool codex-cli
bash scripts/install.sh --tool gemini
```

### Automatisierungsoptionen

| Option | Beschreibung |
|---|---|
| `--dry-run` | Befehle anzeigen (nicht ausführen) |
| `--doctor` | Umgebung und Abhängigkeiten prüfen |
| `--uninstall` | Registrierung bei allen Clients aufheben |

### Laufzeitoptionen

| Option | Befehl | Anwendungsfall |
|---|---|---|
| `--runtime node` (Standard) | `node dist/index.js` | Lokaler Quellcode-Build |
| `--runtime npx` | `npx -y mcp-baepsae@latest` | npm-Registry, keine globale Installation |
| `--runtime bunx` | `bunx mcp-baepsae@latest` | Für Bun-Nutzer |
| `--runtime global` | `mcp-baepsae` | Nach `npm install -g` |

## Client-Unterstützungsmatrix

| Client | Installationspfad | Skript-Ziel | Hinweise |
|---|---|---|---|
| Claude Code | `claude mcp add` | `--tool claude-code` | Multi-Scope via `--claude-scope` |
| Claude Desktop | `claude mcp add --scope user` | `--tool claude-desktop` | Benutzer-Level-Registrierung |
| Codex CLI | `codex mcp add` | `--tool codex-cli` | Funktioniert auch für Codex Desktop |
| Codex Desktop | Codex CLI MCP-Konfiguration | `--tool codex-desktop` | Teilt MCP-Registry mit CLI |
| OpenCode | `~/.config/opencode/opencode.json` | `--tool opencode` | Wird automatisch aktualisiert |
| Gemini | `gemini mcp add` | `--tool gemini` | Benutzer-Scope-Einrichtung |
| Google Antigravity | Gemini-kompatibler MCP-Fluss | `--tool antigravity` | Nutzt Gemini-MCP-Befehlspfad |
| GitHub Copilot | `copilot` oder `gh copilot` | `--tool copilot` | Interaktiv/sitzungsbasiert |

## Manuelle Installation

### Mit npx (empfohlen für npm-Nutzer)

```bash
# Claude Code
claude mcp add baepsae -- npx -y mcp-baepsae@latest

# Codex CLI
codex mcp add baepsae -- npx -y mcp-baepsae@latest

# Gemini CLI
gemini mcp add --scope user --transport stdio baepsae npx -y mcp-baepsae@latest
```

### Mit lokalem Build

```bash
# Claude Code (Projekt-Scope)
claude mcp add --scope project \
  --env="BAEPSAE_NATIVE_PATH=/ABS/PATH/native/.build/release/baepsae-native" \
  baepsae -- node /ABS/PATH/dist/index.js

# Codex CLI
codex mcp add baepsae \
  --env BAEPSAE_NATIVE_PATH=/ABS/PATH/native/.build/release/baepsae-native \
  -- node /ABS/PATH/dist/index.js
```

> Ersetzen Sie `/ABS/PATH` durch Ihren tatsächlichen Projektpfad.
