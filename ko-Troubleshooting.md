# 문제 해결

## 자주 발생하는 문제

### `Invalid environment variable format` (Claude 설정 시)

**원인:** 환경 변수 형식이 올바르지 않음

**해결:**
```bash
bash scripts/install.sh --tool claude-code
# 또는
claude mcp add --env="BAEPSAE_NATIVE_PATH=/path/to/binary" baepsae -- node /path/to/dist/index.js
```

### `Missing native binary` 에러

**원인:** Swift 네이티브 바이너리가 빌드되지 않음

**해결:**
```bash
npm run build
ls native/.build/release/baepsae-native
```

### OpenCode에서 `baepsae`가 표시되지 않음

```bash
bash scripts/install.sh --tool opencode --skip-install --skip-build
cat ~/.config/opencode/opencode.json
```

### Copilot 자동 등록 안 됨

**원인:** Copilot MCP는 인터랙티브/세션 기반

```bash
bash scripts/install.sh --tool copilot --interactive
```

### Real smoke test 건너뜀

**원인:** 부팅된 iOS 시뮬레이터가 없음

```bash
xcrun simctl boot "iPhone 16"
npm run test:real
```

### Accessibility 권한 에러

1. **시스템 설정** > **개인정보 보호 및 보안** > **손쉬운 사용**
2. 터미널 앱을 활성화
3. 앱이 없으면 `+`로 수동 추가
4. 추가 후 터미널 재시작

### 타임아웃 에러

기본 타임아웃은 30초입니다. `describe_ui`에서 필터/페이지네이션 옵션이나 서브트리 모드를 사용하세요.

## 환경 확인

```bash
bash scripts/install.sh --tool all --doctor
```

## 문제 보고

[GitHub Issues](https://github.com/oozoofrog/mcp-baepsae/issues)에 보고해주세요.

포함할 정보: macOS 버전, Node.js 버전, Swift 버전, 에러 메시지, 사용 중인 MCP 클라이언트
