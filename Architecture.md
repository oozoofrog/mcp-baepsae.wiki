# Architecture

## 개요

mcp-baepsae는 두 개의 레이어로 구성됩니다:

```
┌─────────────────────────────────────────┐
│         MCP Client (Claude, Codex, ...) │
└──────────────────┬──────────────────────┘
                   │ stdio (JSON-RPC)
┌──────────────────▼──────────────────────┐
│         TypeScript MCP Server           │
│         (src/index.ts)                  │
│  - MCP 프로토콜 처리                      │
│  - 도구 정의 및 파라미터 검증 (zod)         │
│  - 프로세스 관리 및 타임아웃               │
└──────────────────┬──────────────────────┘
                   │ subprocess (spawn)
┌──────────────────▼──────────────────────┐
│         Swift Native Bridge             │
│         (native/Sources/main.swift)     │
│  - macOS Accessibility API              │
│  - iOS Simulator 제어 (simctl)           │
│  - UI 요소 탐색 및 조작                   │
└─────────────────────────────────────────┘
```

## 프로젝트 구조

```
mcp-baepsae/
├── src/
│   └── index.ts            # MCP 서버 (TypeScript) — 1100줄
├── native/
│   ├── Package.swift       # Swift 패키지 정의
│   └── Sources/
│       └── main.swift      # 네이티브 바이너리 — 1829줄
├── scripts/
│   └── install.sh          # MCP 클라이언트 자동 설치 스크립트
├── tests/
│   ├── mcp.contract.test.mjs  # Contract 테스트
│   └── mcp.real.test.mjs      # 실제 시뮬레이터 테스트
├── dist/                   # 빌드된 JS 출력
├── server.json             # MCP 서버 메타데이터
├── package.json
└── tsconfig.json
```

## 통신 흐름

1. **MCP 클라이언트** → stdio를 통해 JSON-RPC 메시지 전송
2. **TypeScript 서버** (`@modelcontextprotocol/sdk`)가 요청을 파싱
3. `zod`로 파라미터 검증
4. **네이티브 바이너리**를 `spawn`으로 실행, 서브커맨드와 인자 전달
5. 결과를 파싱하여 MCP 응답으로 반환

## 네이티브 바이너리 해석

| 서브커맨드 | 기능 |
|---|---|
| `describe-ui` | Accessibility 트리 탐색 |
| `search-ui` | UI 요소 검색 |
| `tap` | 좌표/ID 기반 탭 |
| `type` | 텍스트 입력 |
| `swipe` | 스와이프 제스처 |
| `key` / `key-sequence` / `key-combo` | 키보드 입력 |
| `screenshot` / `screenshot-app` | 화면 캡처 |
| `record-video` / `stream-video` | 비디오 녹화/스트리밍 |
| ... | 기타 UI 자동화 명령 |

## 기술 스택

- **TypeScript** + `@modelcontextprotocol/sdk` — MCP 프로토콜 구현
- **zod** — 런타임 스키마 검증
- **Swift 6** — macOS Accessibility API 네이티브 브리지
- **Node.js 18+** — 서버 런타임
