# Contributing

mcp-baepsae에 기여해주셔서 감사합니다! 🐦

## 개발 환경 설정

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## 프로젝트 구조

- `src/index.ts` — TypeScript MCP 서버 (도구 정의, 파라미터 검증, 프로세스 관리)
- `native/Sources/main.swift` — Swift 네이티브 바이너리 (Accessibility API, simctl)
- `scripts/install.sh` — MCP 클라이언트 설치 스크립트
- `tests/` — Contract 및 통합 테스트

## 개발 워크플로우

### 빌드

```bash
npm run build          # TypeScript + Swift 전체 빌드
npm run build:ts       # TypeScript만
npm run build:native   # Swift 네이티브만
npm run dev            # TypeScript watch 모드
```

### 테스트

```bash
npm test               # Contract 테스트
npm run test:real      # 실제 시뮬레이터 테스트 (부팅 필요)
npm run verify         # 전체 테스트
```

### 새 도구 추가

1. **TypeScript 서버** (`src/index.ts`):
   - `zod` 스키마로 파라미터 정의
   - MCP 도구 등록
   - 네이티브 바이너리 서브커맨드 호출 로직 추가

2. **Swift 네이티브** (`native/Sources/main.swift`):
   - 새 서브커맨드 구현
   - Accessibility API 또는 simctl 연동

3. **테스트** 추가:
   - `tests/mcp.contract.test.mjs`에 contract 테스트
   - `tests/mcp.real.test.mjs`에 실제 동작 테스트

4. **문서** 업데이트:
   - `README.md` / `README-KR.md`
   - Wiki Tool Reference

## 코드 스타일

- TypeScript: 프로젝트 `tsconfig.json` 설정 준수
- Swift: Swift 6 concurrency 모델 사용
- 파라미터 검증은 반드시 `zod`를 사용

## Pull Request

1. Fork 후 feature 브랜치 생성
2. `npm run verify`로 모든 테스트 통과 확인
3. PR 설명에 변경 사항과 테스트 결과 기재

## 라이선스

MIT License — 기여한 코드도 동일 라이선스가 적용됩니다.
