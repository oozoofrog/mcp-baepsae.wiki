# MCPクライアント設定

## 自動インストール（推奨）

```bash
bash scripts/install.sh --tool all
```

### 個別クライアントへの登録

```bash
bash scripts/install.sh --tool claude-code
bash scripts/install.sh --tool codex-cli
bash scripts/install.sh --tool gemini
```

### 自動化フラグ

| フラグ | 説明 |
|---|---|
| `--dry-run` | 実行せずにコマンドをプレビュー |
| `--doctor` | 環境と依存関係を検証 |
| `--uninstall` | すべてのクライアントから登録を削除 |

### ランタイムオプション

| フラグ | コマンド | 用途 |
|---|---|---|
| `--runtime node`（デフォルト） | `node dist/index.js` | ローカルソースビルド |
| `--runtime npx` | `npx -y mcp-baepsae@latest` | npmレジストリ、グローバルインストール不要 |
| `--runtime bunx` | `bunx mcp-baepsae@latest` | Bunユーザー向け |
| `--runtime global` | `mcp-baepsae` | `npm install -g`後 |

## クライアントサポートマトリックス

| クライアント | インストールパス | スクリプトターゲット | 備考 |
|---|---|---|---|
| Claude Code | `claude mcp add` | `--tool claude-code` | `--claude-scope`でマルチスコープ |
| Claude Desktop | `claude mcp add --scope user` | `--tool claude-desktop` | ユーザーレベル登録 |
| Codex CLI | `codex mcp add` | `--tool codex-cli` | Codex Desktopでも動作 |
| Codex Desktop | Codex CLI MCP設定 | `--tool codex-desktop` | CLIとMCPレジストリを共有 |
| OpenCode | `~/.config/opencode/opencode.json` | `--tool opencode` | インストーラーで自動更新 |
| Gemini | `gemini mcp add` | `--tool gemini` | ユーザースコープ設定 |
| Google Antigravity | Gemini互換MCPフロー | `--tool antigravity` | Gemini MCPコマンドパスを使用 |
| GitHub Copilot | `copilot`または`gh copilot` | `--tool copilot` | インタラクティブ/セッションベース |

## 手動インストール

### npxの使用（npmユーザーに推奨）

```bash
# Claude Code
claude mcp add baepsae -- npx -y mcp-baepsae@latest

# Codex CLI
codex mcp add baepsae -- npx -y mcp-baepsae@latest

# Gemini CLI
gemini mcp add --scope user --transport stdio baepsae npx -y mcp-baepsae@latest
```

### ローカルビルドの使用

```bash
# Claude Code（プロジェクトスコープ）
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

> `/ABS/PATH`を実際のプロジェクトパスに置き換えてください。

## LLMエージェント向けクイックセットアップ

```bash
# すべてのクライアントに登録（1コマンド）
bash scripts/install.sh --tool all

# またはnpxで直接登録
claude mcp add baepsae -- npx -y mcp-baepsae@latest
codex mcp add baepsae -- npx -y mcp-baepsae@latest
```
