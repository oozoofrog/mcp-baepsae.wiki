# Configuration du client MCP

## Installation automatique (recommandée)

```bash
bash scripts/install.sh --tool all
```

### Cibler des clients individuels

```bash
bash scripts/install.sh --tool claude-code
bash scripts/install.sh --tool codex-cli
bash scripts/install.sh --tool gemini
```

### Drapeaux d'automatisation

| Drapeau | Description |
|---|---|
| `--dry-run` | Prévisualiser les commandes sans les exécuter |
| `--doctor` | Valider l'environnement et les dépendances |
| `--uninstall` | Supprimer l'enregistrement de tous les clients |

### Options d'exécution

| Drapeau | Commande | Cas d'usage |
|---|---|---|
| `--runtime node` (par défaut) | `node dist/index.js` | Construction de source locale |
| `--runtime npx` | `npx -y mcp-baepsae@latest` | Registre npm, pas d'installation globale |
| `--runtime bunx` | `bunx mcp-baepsae@latest` | Utilisateurs de Bun |
| `--runtime global` | `mcp-baepsae` | Après `npm install -g` |

## Matrice de support client

| Client | Chemin d'installation | Cible du script | Remarques |
|---|---|---|---|
| Claude Code | `claude mcp add` | `--tool claude-code` | Multi-portée via `--claude-scope` |
| Claude Desktop | `claude mcp add --scope user` | `--tool claude-desktop` | Enregistrement au niveau utilisateur |
| Codex CLI | `codex mcp add` | `--tool codex-cli` | Fonctionne aussi pour Codex Desktop |
| Codex Desktop | Config MCP Codex CLI | `--tool codex-desktop` | Partage le registre MCP avec CLI |
| OpenCode | `~/.config/opencode/opencode.json` | `--tool opencode` | Mis à jour automatiquement par l'installateur |
| Gemini | `gemini mcp add` | `--tool gemini` | Configuration de portée utilisateur |
| Google Antigravity | Flux MCP compatible Gemini | `--tool antigravity` | Utilise le chemin de commande MCP Gemini |
| GitHub Copilot | `copilot` ou `gh copilot` | `--tool copilot` | Interactif/basé sur une session |

## Installation manuelle

### Utilisation de npx (recommandé pour les utilisateurs npm)

```bash
# Claude Code
claude mcp add baepsae -- npx -y mcp-baepsae@latest

# Codex CLI
codex mcp add baepsae -- npx -y mcp-baepsae@latest

# Gemini CLI
gemini mcp add --scope user --transport stdio baepsae npx -y mcp-baepsae@latest
```

### Utilisation de la construction locale

```bash
# Claude Code (portée projet)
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

> Remplacer `/ABS/PATH` par votre chemin de projet réel.

## Configuration rapide pour les agents LLM

```bash
# S'enregistrer pour tous les clients (une seule commande)
bash scripts/install.sh --tool all

# Ou s'enregistrer directement via npx
claude mcp add baepsae -- npx -y mcp-baepsae@latest
codex mcp add baepsae -- npx -y mcp-baepsae@latest
```
