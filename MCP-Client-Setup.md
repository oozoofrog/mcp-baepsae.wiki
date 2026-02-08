# MCP Client Setup

## 자동 설치 (권장)

```bash
bash scripts/install.sh --tool all
```

### 개별 클라이언트 지정

```bash
bash scripts/install.sh --tool claude-code
bash scripts/install.sh --tool codex-cli
bash scripts/install.sh --tool gemini
```

### 자동화 플래그

| 플래그 | 설명 |
|---|---|
| `--dry-run` | 명령어 미리보기 (실행하지 않음) |
| `--doctor` | 환경 및 의존성 검증 |
| `--uninstall` | 모든 클라이언트에서 등록 해제 |

### 런타임 옵션

| 플래그 | 실행 명령 | 용도 |
|---|---|---|
| `--runtime node` (기본값) | `node dist/index.js` | 로컬 소스 빌드 |
| `--runtime npx` | `npx -y mcp-baepsae@latest` | npm 레지스트리, 전역 설치 불필요 |
| `--runtime bunx` | `bunx mcp-baepsae@latest` | Bun 사용자 |
| `--runtime global` | `mcp-baepsae` | `npm install -g` 후 사용 |

## 클라이언트별 지원 매트릭스

| 클라이언트 | 설치 경로 | 스크립트 타겟 | 비고 |
|---|---|---|---|
| Claude Code | `claude mcp add` | `--tool claude-code` | `--claude-scope`로 multi-scope 지원 |
| Claude Desktop | `claude mcp add --scope user` | `--tool claude-desktop` | User-level 등록 |
| Codex CLI | `codex mcp add` | `--tool codex-cli` | Codex Desktop 설정에도 적용 |
| Codex Desktop | Codex CLI MCP 설정 | `--tool codex-desktop` | CLI와 동일한 MCP 레지스트리 사용 |
| OpenCode | `~/.config/opencode/opencode.json` | `--tool opencode` | 인스톨러가 자동 업데이트 |
| Gemini | `gemini mcp add` | `--tool gemini` | User scope 설정 |
| Google Antigravity | Gemini 호환 MCP 경로 | `--tool antigravity` | Gemini MCP 명령 사용 |
| GitHub Copilot | `copilot` 또는 `gh copilot` | `--tool copilot` | 인터랙티브/세션 기반 |

## 수동 설치

### npx 사용 (npm 사용자 권장)

```bash
# Claude Code
claude mcp add baepsae -- npx -y mcp-baepsae@latest

# Codex CLI
codex mcp add baepsae -- npx -y mcp-baepsae@latest

# Gemini CLI
gemini mcp add --scope user --transport stdio baepsae npx -y mcp-baepsae@latest
```

### 로컬 빌드 사용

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

> `/ABS/PATH`를 실제 프로젝트 경로로 대체하세요.

## LLM 에이전트를 위한 빠른 설정

LLM 에이전트가 이 MCP 서버를 자동 설정할 때:

```bash
# 모든 클라이언트에 등록 (원커맨드)
bash scripts/install.sh --tool all

# npx로 직접 등록 (npm 설치 시)
claude mcp add baepsae -- npx -y mcp-baepsae@latest
codex mcp add baepsae -- npx -y mcp-baepsae@latest
```
