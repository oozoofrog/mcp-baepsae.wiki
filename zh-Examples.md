# 示例

## iOS模拟器自动化

### 列出模拟器

```javascript
list_simulators({})
```

### 打开URL

```javascript
open_url({ udid: "SIMULATOR_UDID", url: "https://m.naver.com" })
```

### 应用管理

```javascript
// 安装应用
install_app({ udid: "...", path: "/path/to/App.app" })

// 启动Safari
launch_app({ udid: "...", bundleId: "com.apple.mobilesafari" })

// 终止Safari
terminate_app({ udid: "...", bundleId: "com.apple.mobilesafari" })

// 卸载应用
uninstall_app({ udid: "...", bundleId: "com.example.myapp" })
```

### 截图

```javascript
screenshot({ udid: "..." })
```

### UI探索和交互

```javascript
// 获取辅助功能树
describe_ui({ udid: "..." })

// 搜索UI元素
search_ui({ udid: "...", query: "Login" })

// 点击元素
tap({ udid: "...", elementId: "login_button" })

// 输入文本
type_text({ udid: "...", text: "hello@example.com" })
```

### 手势

```javascript
// 滑动
swipe({ udid: "...", startX: 200, startY: 500, endX: 200, endY: 100 })

// 预设手势
gesture({ udid: "...", gesture: "scroll-down" })
```

---

## macOS应用自动化

### 列出运行中的应用

```javascript
list_apps({})
```

### 应用截图

```javascript
screenshot_app({ bundleId: "com.apple.Safari" })
```

### 获取聚焦的应用

```javascript
get_focused_app({})
```

### 执行菜单操作

```javascript
menu_action({ bundleId: "com.apple.Safari", menuPath: "File > New Window" })
```

### 滚动

```javascript
scroll({ bundleId: "com.apple.Safari", deltaY: -3 })
```

---

## 跨平台操作

### 剪贴板

```javascript
// 读取
clipboard({ udid: "...", action: "read" })

// 写入
clipboard({ bundleId: "com.apple.TextEdit", action: "write", text: "Hello!" })
```

### 拖放

```javascript
drag_drop({
  bundleId: "com.apple.Finder",
  startX: 100, startY: 200,
  endX: 400, endY: 200
})
```

### 键盘快捷键

```javascript
// Cmd+C（复制）
key_combo({ bundleId: "com.apple.TextEdit", modifiers: ["command"], keycode: 8 })
```
