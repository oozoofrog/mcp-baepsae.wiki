# Examples

## iOS Simulator Automation

### List Simulators

```javascript
list_simulators({})
```

### Open a URL

```javascript
open_url({ udid: "SIMULATOR_UDID", url: "https://m.naver.com" })
```

### App Management

```javascript
// Install an app
install_app({ udid: "...", path: "/path/to/App.app" })

// Launch Safari
launch_app({ udid: "...", bundleId: "com.apple.mobilesafari" })

// Terminate Safari
terminate_app({ udid: "...", bundleId: "com.apple.mobilesafari" })

// Uninstall an app
uninstall_app({ udid: "...", bundleId: "com.example.myapp" })
```

### Screenshot

```javascript
screenshot({ udid: "..." })
```

### UI Exploration and Interaction

```javascript
// Get the accessibility tree
describe_ui({ udid: "..." })

// Search for UI elements
search_ui({ udid: "...", query: "Login" })

// Tap an element
tap({ udid: "...", elementId: "login_button" })

// Type text
type_text({ udid: "...", text: "hello@example.com" })
```

### Gestures

```javascript
// Swipe
swipe({ udid: "...", startX: 200, startY: 500, endX: 200, endY: 100 })

// Preset gesture
gesture({ udid: "...", gesture: "scroll-down" })
```

---

## macOS App Automation

### List Running Apps

```javascript
list_apps({})
```

### App Screenshot

```javascript
screenshot_app({ bundleId: "com.apple.Safari" })
```

### Get Focused App

```javascript
get_focused_app({})
```

### Execute Menu Action

```javascript
menu_action({ bundleId: "com.apple.Safari", menuPath: "File > New Window" })
```

### Scroll

```javascript
scroll({ bundleId: "com.apple.Safari", deltaY: -3 })
```

---

## Cross-Platform Operations

### Clipboard

```javascript
// Read
clipboard({ udid: "...", action: "read" })

// Write
clipboard({ bundleId: "com.apple.TextEdit", action: "write", text: "Hello!" })
```

### Drag and Drop

```javascript
drag_drop({
  bundleId: "com.apple.Finder",
  startX: 100, startY: 200,
  endX: 400, endY: 200
})
```

### Keyboard Shortcuts

```javascript
// Cmd+C (copy)
key_combo({ bundleId: "com.apple.TextEdit", modifiers: ["command"], keycode: 8 })
```
