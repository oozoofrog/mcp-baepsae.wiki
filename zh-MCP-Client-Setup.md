# MCP客户端设置

## 自动安装（推荐）

```bash
bash scripts/install.sh --tool all
```

### 针对单个客户端

```bash
bash scripts/install.sh --tool claude-code
bash scripts/install.sh --tool codex-cli
bash scripts/install.sh --tool gemini
```

### 自动化标志

| 标志 | 说明 |
|---|---|
| `--dry-run` | 预览命令而不执行 |
| `--doctor` | 验证环境和依赖项 |
| `--uninstall` | 从所有客户端中移除注册 |

### 运行时选项

| 标志 | 命令 | 用途 |
|---|---|---|
| `--runtime node`（默认） | `node dist/index.js` | 本地源代码构建 |
| `--runtime npx` | `npx -y mcp-baepsae@latest` | npm注册表，无需全局安装 |
| `--runtime bunx` | `bunx mcp-baepsae@latest` | Bun用户 |
| `--runtime global` | `mcp-baepsae` | 在`npm install -g`之后 |

## 客户端支持矩阵

| 客户端 | 安装路径 | 脚本目标 | 备注 |
|---|---|---|---|
| Claude Code | `claude mcp add` | `--tool claude-code` | 通过`--claude-scope`支持多作用域 |
| Claude Desktop | `claude mcp add --scope user` | `--tool claude-desktop` | 用户级注册 |
| Codex CLI | `codex mcp add` | `--tool codex-cli` | 也适用于Codex Desktop |
| Codex Desktop | Codex CLI MCP配置 | `--tool codex-desktop` | 与CLI共享MCP注册表 |
| OpenCode | `~/.config/opencode/opencode.json` | `--tool opencode` | 由安装程序自动更新 |
| Gemini | `gemini mcp add` | `--tool gemini` | 用户作用域设置 |
| Google Antigravity | Gemini兼容的MCP流程 | `--tool antigravity` | 使用Gemini MCP命令路径 |
| GitHub Copilot | `copilot`或`gh copilot` | `--tool copilot` | 交互式/基于会话 |

## 手动安装

### 使用npx（推荐给npm用户）

```bash
# Claude Code
claude mcp add baepsae -- npx -y mcp-baepsae@latest

# Codex CLI
codex mcp add baepsae -- npx -y mcp-baepsae@latest

# Gemini CLI
gemini mcp add --scope user --transport stdio baepsae npx -y mcp-baepsae@latest
```

### 使用本地构建

```bash
# Claude Code（项目作用域）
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

> 将`/ABS/PATH`替换为您的实际项目路径。

## LLM代理快速设置

```bash
# 注册到所有客户端（一条命令）
bash scripts/install.sh --tool all

# 或通过npx直接注册
claude mcp add baepsae -- npx -y mcp-baepsae@latest
codex mcp add baepsae -- npx -y mcp-baepsae@latest
```
