# Tool Reference

mcp-baepsae는 총 **32개의 MCP 도구**를 제공하며, 플랫폼별로 분류됩니다.

---

## iOS Simulator 전용 (11개)

### `list_simulators`
사용 가능한 iOS 시뮬레이터 목록을 반환합니다.

### `screenshot`
시뮬레이터 화면을 캡처합니다.
- **매개변수:** `udid` (시뮬레이터 UDID)

### `record_video`
시뮬레이터 화면을 녹화합니다.
- **매개변수:** `udid`, `outputPath`, `duration` (선택)

### `stream_video`
비디오 프레임을 스트리밍합니다.
- **매개변수:** `udid`

### `open_url`
시뮬레이터에서 URL을 엽니다 (Safari/딥링크).
- **매개변수:** `udid`, `url`

### `install_app`
.app 또는 .ipa 파일을 설치합니다.
- **매개변수:** `udid`, `path`

### `launch_app`
Bundle ID로 앱을 실행합니다.
- **매개변수:** `udid`, `bundleId`

### `terminate_app`
실행 중인 앱을 종료합니다.
- **매개변수:** `udid`, `bundleId`

### `uninstall_app`
앱을 제거합니다.
- **매개변수:** `udid`, `bundleId`

### `button`
하드웨어 버튼을 시뮬레이션합니다.
- **지원 버튼:** `home`, `lock`, `side-button`, `siri`, `apple-pay`
- **매개변수:** `udid`, `button`

### `gesture`
프리셋 제스처를 수행합니다.
- **지원 제스처:** `scroll-up/down/left/right`, `swipe-from-left/right/top/bottom-edge`
- **매개변수:** `udid`, `gesture`

---

## macOS 전용 (4개)

### `list_apps`
실행 중인 macOS 앱 목록을 반환합니다.

### `scroll`
스크롤 휠 이벤트를 발생시킵니다.
- **매개변수:** `bundleId` 또는 `appName`, `deltaX`, `deltaY`

### `menu_action`
메뉴 바 액션을 실행합니다.
- **매개변수:** `bundleId` 또는 `appName`, `menuPath`

### `get_focused_app`
현재 포커스된 앱 정보를 반환합니다.

---

## 크로스 플랫폼 — iOS Simulator + macOS (15개)

대상 지정은 `udid` (iOS), `bundleId` (macOS), 또는 `appName` (macOS) 중 하나를 사용합니다.

### `describe_ui`
접근성 트리를 반환합니다.
- **옵션:** 페이지네이션, 필터, 서브트리, 요약 모드

### `search_ui`
텍스트/ID/레이블로 UI 요소를 검색합니다.
- **매개변수:** `query`

### `tap`
좌표 또는 요소 ID/레이블로 탭합니다.
- **옵션:** 더블클릭 지원

### `type_text`
텍스트를 입력합니다.
- **매개변수:** `text`

### `swipe`
스와이프 제스처를 수행합니다.
- **매개변수:** `startX`, `startY`, `endX`, `endY`, `duration` (선택)

### `key`
HID 키코드를 입력합니다.
- **매개변수:** `keycode` (0-255)

### `key_sequence`
순차적으로 여러 키코드를 입력합니다.
- **매개변수:** `keycodes` (배열)

### `key_combo`
수정자 + 키 조합을 입력합니다.
- **매개변수:** `modifiers`, `keycode`

### `touch`
터치 다운/업 이벤트를 발생시킵니다.
- **매개변수:** `x`, `y`, `action` (down/up)

### `right_click`
ID/레이블 또는 좌표로 우클릭합니다.

### `drag_drop`
드래그 앤 드롭을 수행합니다.
- **매개변수:** `startX`, `startY`, `endX`, `endY`

### `clipboard`
클립보드를 읽거나 씁니다.
- **매개변수:** `action` (read/write), `text` (write 시)

### `list_windows`
앱 윈도우 목록을 반환합니다.

### `activate_app`
앱을 포그라운드로 가져옵니다.

### `screenshot_app`
앱 윈도우를 캡처합니다.
- **매개변수:** `bundleId`

---

## 유틸리티 (2개)

### `baepsae_help`
도움말 정보를 표시합니다.

### `baepsae_version`
버전 정보를 표시합니다.
