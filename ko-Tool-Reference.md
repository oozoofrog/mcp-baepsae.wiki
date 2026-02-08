# 도구 레퍼런스

mcp-baepsae는 총 **32개의 MCP 도구**를 제공하며, 플랫폼별로 분류됩니다.

---

## iOS Simulator 전용 (11개)

| 도구 | 설명 |
|---|---|
| `list_simulators` | 사용 가능한 iOS 시뮬레이터 목록 |
| `screenshot` | 시뮬레이터 화면 캡처 |
| `record_video` | 시뮬레이터 화면 녹화 |
| `stream_video` | 비디오 프레임 스트리밍 |
| `open_url` | URL 열기 (Safari/딥링크) |
| `install_app` | .app 또는 .ipa 설치 |
| `launch_app` | Bundle ID로 앱 실행 |
| `terminate_app` | 실행 중인 앱 종료 |
| `uninstall_app` | 앱 제거 |
| `button` | 하드웨어 버튼 (home, lock, side, siri, apple-pay) |
| `gesture` | 프리셋 제스처 (scroll, swipe-edge) |

## macOS 전용 (4개)

| 도구 | 설명 |
|---|---|
| `list_apps` | 실행 중인 macOS 앱 목록 |
| `scroll` | 스크롤 휠 이벤트 |
| `menu_action` | 메뉴 바 액션 실행 |
| `get_focused_app` | 포커스된 앱 정보 |

## 크로스 플랫폼 — iOS Simulator + macOS (15개)

| 도구 | 설명 |
|---|---|
| `describe_ui` | 접근성 트리 (페이지네이션, 필터, 서브트리, 요약) |
| `search_ui` | 텍스트/ID/레이블로 UI 요소 검색 |
| `tap` | 좌표 또는 요소 ID/레이블로 탭 (더블클릭 지원) |
| `type_text` | 텍스트 입력 |
| `swipe` | 스와이프 제스처 |
| `key` | HID 키코드 입력 |
| `key_sequence` | 순차적 키코드 입력 |
| `key_combo` | 수정자 + 키 조합 |
| `touch` | 터치 다운/업 이벤트 |
| `right_click` | ID/레이블 또는 좌표로 우클릭 |
| `drag_drop` | 드래그 앤 드롭 |
| `clipboard` | 클립보드 읽기/쓰기 |
| `list_windows` | 앱 윈도우 목록 |
| `activate_app` | 앱을 포그라운드로 |
| `screenshot_app` | 앱 윈도우 캡처 |

## 유틸리티 (2개)

| 도구 | 설명 |
|---|---|
| `baepsae_help` | 도움말 정보 |
| `baepsae_version` | 버전 정보 |
