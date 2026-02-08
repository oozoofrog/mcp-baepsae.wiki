# Getting Started

## 사전 요구 사항

| 항목 | 최소 버전 |
|---|---|
| macOS | 14+ |
| Xcode + iOS Simulator | 최신 권장 |
| Node.js | 18+ |
| Swift | 6+ |

## 설치

### Option A: npm (가장 간편)

```bash
# 설치 없이 바로 실행
npx mcp-baepsae@latest

# 또는 전역 설치
npm install -g mcp-baepsae
```

> macOS에서는 설치 시 Swift 네이티브 바이너리가 자동 빌드됩니다. Swift가 없어도 simctl 기반 기능은 정상 작동합니다.

### Option B: 소스에서 빌드

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## 권한 설정

**Accessibility 권한이 필요합니다** (`describe_ui`, `tap` by ID 등 UI 자동화 기능).

1. **시스템 설정** > **개인정보 보호 및 보안** > **손쉬운 사용**
2. 사용 중인 터미널(Terminal, iTerm2, VSCode) 또는 명령 실행기(`node`, `openclaw`)를 활성화
3. 앱이 목록에 없으면 `+` 버튼으로 수동 추가

## 빠른 시작

설치 후, MCP 클라이언트에 등록하면 바로 사용할 수 있습니다:

```bash
# 모든 지원 클라이언트에 한 번에 등록
bash scripts/install.sh --tool all
```

자세한 클라이언트별 설정은 [[MCP Client Setup]] 페이지를 참조하세요.

## 빌드 명령어

```bash
npm run build       # TypeScript + Swift 네이티브 바이너리 빌드
npm test            # Contract/integration 테스트
npm run test:real   # 실제 시뮬레이터 스모크 테스트 (부팅된 시뮬레이터 필요)
npm run verify      # test + test:real 모두 실행
```
