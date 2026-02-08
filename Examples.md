# Examples

## iOS Simulator 자동화

### 시뮬레이터 목록 조회

```javascript
list_simulators({})
```

### URL 열기

```javascript
open_url({ udid: "SIMULATOR_UDID", url: "https://m.naver.com" })
```

### 앱 관리

```javascript
// 앱 설치
install_app({ udid: "...", path: "/path/to/App.app" })

// 앱 실행
launch_app({ udid: "...", bundleId: "com.apple.mobilesafari" })

// 앱 종료
terminate_app({ udid: "...", bundleId: "com.apple.mobilesafari" })

// 앱 제거
uninstall_app({ udid: "...", bundleId: "com.example.myapp" })
```

### 스크린샷 캡처

```javascript
screenshot({ udid: "..." })
```

### UI 탐색 및 상호작용

```javascript
// UI 트리 조회
describe_ui({ udid: "..." })

// UI 요소 검색
search_ui({ udid: "...", query: "로그인" })

// 요소 탭
tap({ udid: "...", elementId: "login_button" })

// 텍스트 입력
type_text({ udid: "...", text: "hello@example.com" })
```

### 제스처

```javascript
// 스와이프
swipe({ udid: "...", startX: 200, startY: 500, endX: 200, endY: 100 })

// 프리셋 제스처
gesture({ udid: "...", gesture: "scroll-down" })
```

---

## macOS 앱 자동화

### 실행 중인 앱 목록

```javascript
list_apps({})
```

### 앱 스크린샷

```javascript
screenshot_app({ bundleId: "com.apple.Safari" })
```

### 포커스된 앱 확인

```javascript
get_focused_app({})
```

### 메뉴 액션 실행

```javascript
menu_action({ bundleId: "com.apple.Safari", menuPath: "File > New Window" })
```

### 스크롤

```javascript
scroll({ bundleId: "com.apple.Safari", deltaY: -3 })
```

---

## 크로스 플랫폼 작업

### 클립보드 연동

```javascript
// 읽기
clipboard({ udid: "...", action: "read" })

// 쓰기
clipboard({ bundleId: "com.apple.TextEdit", action: "write", text: "Hello!" })
```

### 드래그 앤 드롭

```javascript
drag_drop({
  bundleId: "com.apple.Finder",
  startX: 100, startY: 200,
  endX: 400, endY: 200
})
```

### 키보드 단축키

```javascript
// Cmd+C (복사)
key_combo({ bundleId: "com.apple.TextEdit", modifiers: ["command"], keycode: 8 })
```
