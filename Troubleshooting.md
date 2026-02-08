# Troubleshooting

## 자주 발생하는 문제

### `Invalid environment variable format` (Claude 설정 시)

**원인:** 환경 변수 형식이 올바르지 않음

**해결:**
```bash
# 최신 install.sh 사용
bash scripts/install.sh --tool claude-code

# 또는 올바른 형식으로 직접 지정
claude mcp add --env="BAEPSAE_NATIVE_PATH=/path/to/binary" baepsae -- node /path/to/dist/index.js
```

### `Missing native binary` 에러

**원인:** Swift 네이티브 바이너리가 빌드되지 않음

**해결:**
```bash
npm run build
# 확인
ls native/.build/release/baepsae-native
```

### OpenCode에서 `baepsae`가 표시되지 않음

**해결:**
```bash
bash scripts/install.sh --tool opencode --skip-install --skip-build
# 설정 파일 확인
cat ~/.config/opencode/opencode.json
```

### Copilot 자동 등록 안 됨

**원인:** Copilot MCP는 인터랙티브/세션 기반으로 동작

**해결:**
```bash
bash scripts/install.sh --tool copilot --interactive
```

### Real smoke test가 건너뛰어짐

**원인:** 부팅된 iOS 시뮬레이터가 없음

**해결:**
```bash
# 시뮬레이터 부팅 후 테스트
xcrun simctl boot "iPhone 16"
npm run test:real
```

### Accessibility 권한 에러

`describe_ui`, `tap` 등 UI 자동화 도구가 동작하지 않을 때:

1. **시스템 설정** > **개인정보 보호 및 보안** > **손쉬운 사용**
2. 터미널 앱 (Terminal, iTerm2, VSCode 등)을 활성화
3. 앱이 없으면 `+`로 수동 추가
4. 추가 후 터미널 재시작

### 타임아웃 에러

기본 타임아웃은 30초입니다. `describe_ui`가 복잡한 앱에서 느릴 수 있습니다.

**팁:**
- `describe_ui`에서 필터/페이지네이션 옵션 사용
- 서브트리 모드로 특정 영역만 조회

## 환경 확인

```bash
# 의존성 및 환경 상태 진단
bash scripts/install.sh --tool all --doctor
```

## 문제 보고

해결되지 않는 문제는 [GitHub Issues](https://github.com/oozoofrog/mcp-baepsae/issues)에 보고해주세요.

포함할 정보:
- macOS 버전
- Node.js 버전 (`node --version`)
- Swift 버전 (`swift --version`)
- 에러 메시지 전문
- 사용 중인 MCP 클라이언트
