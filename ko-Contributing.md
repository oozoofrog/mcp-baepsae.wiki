# 기여 가이드

mcp-baepsae에 기여해주셔서 감사합니다! 🐦

## 개발 환경 설정

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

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

1. **TypeScript 서버** (`src/index.ts`): `zod` 스키마 정의 → MCP 도구 등록 → 네이티브 호출
2. **Swift 네이티브** (`native/Sources/main.swift`): 서브커맨드 구현
3. **테스트** 추가: contract + real 테스트
4. **문서** 업데이트: README + Wiki

## 코드 스타일

- TypeScript: `tsconfig.json` 설정 준수
- Swift: Swift 6 concurrency 모델
- 파라미터 검증은 반드시 `zod` 사용

## Pull Request

1. Fork 후 feature 브랜치 생성
2. `npm run verify`로 테스트 통과 확인
3. PR 설명에 변경 사항과 테스트 결과 기재

## 라이선스

MIT License
