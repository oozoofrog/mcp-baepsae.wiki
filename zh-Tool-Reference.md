# 工具参考

mcp-baepsae提供总共**32个MCP工具**，按平台组织。

---

## 仅限iOS模拟器（11个）

### `list_simulators`
列出可用的iOS模拟器。

### `screenshot`
捕获模拟器屏幕。
- **参数：** `udid`（模拟器UDID）

### `record_video`
录制模拟器屏幕。
- **参数：** `udid`、`outputPath`、`duration`（可选）

### `stream_video`
从模拟器流式传输视频帧。
- **参数：** `udid`

### `open_url`
在模拟器中打开URL（Safari/深度链接）。
- **参数：** `udid`、`url`

### `install_app`
安装.app或.ipa文件。
- **参数：** `udid`、`path`

### `launch_app`
通过Bundle ID启动应用。
- **参数：** `udid`、`bundleId`

### `terminate_app`
终止正在运行的应用。
- **参数：** `udid`、`bundleId`

### `uninstall_app`
卸载应用。
- **参数：** `udid`、`bundleId`

### `button`
模拟硬件按钮按压。
- **支持的按钮：** `home`、`lock`、`side-button`、`siri`、`apple-pay`
- **参数：** `udid`、`button`

### `gesture`
执行预设手势。
- **支持的手势：** `scroll-up/down/left/right`、`swipe-from-left/right/top/bottom-edge`
- **参数：** `udid`、`gesture`

---

## 仅限macOS（4个）

### `list_apps`
列出正在运行的macOS应用程序。

### `scroll`
发送滚轮事件。
- **参数：** `bundleId`或`appName`、`deltaX`、`deltaY`

### `menu_action`
执行菜单栏操作。
- **参数：** `bundleId`或`appName`、`menuPath`

### `get_focused_app`
返回当前聚焦的应用信息。

---

## 跨平台 — iOS模拟器 + macOS（15个）

目标使用以下之一指定：`udid`（iOS）、`bundleId`（macOS）或`appName`（macOS）。

### `describe_ui`
返回辅助功能树。
- **选项：** 分页、过滤器、子树、摘要模式

### `search_ui`
按文本/ID/标签搜索UI元素。
- **参数：** `query`

### `tap`
通过坐标或元素ID/标签点击。
- **选项：** 支持双击

### `type_text`
输入文本。
- **参数：** `text`

### `swipe`
执行滑动手势。
- **参数：** `startX`、`startY`、`endX`、`endY`、`duration`（可选）

### `key`
发送HID键码。
- **参数：** `keycode`（0-255）

### `key_sequence`
发送连续键码。
- **参数：** `keycodes`（数组）

### `key_combo`
发送修饰键+键组合。
- **参数：** `modifiers`、`keycode`

### `touch`
发送触摸按下/抬起事件。
- **参数：** `x`、`y`、`action`（down/up）

### `right_click`
通过ID/标签或坐标右键点击。

### `drag_drop`
执行拖放操作。
- **参数：** `startX`、`startY`、`endX`、`endY`

### `clipboard`
读取或写入剪贴板。
- **参数：** `action`（read/write）、`text`（用于write）

### `list_windows`
列出应用窗口。

### `activate_app`
将应用置于前台。

### `screenshot_app`
捕获应用窗口截图。
- **参数：** `bundleId`

---

## 实用工具（2个）

### `baepsae_help`
显示帮助信息。

### `baepsae_version`
显示版本信息。
