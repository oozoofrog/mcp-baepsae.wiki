# Tool Reference

mcp-baepsae provides a total of **32 MCP tools**, organized by platform.

---

## iOS Simulator Only (11)

### `list_simulators`
Lists available iOS simulators.

### `screenshot`
Captures the simulator screen.
- **Parameters:** `udid` (simulator UDID)

### `record_video`
Records the simulator screen.
- **Parameters:** `udid`, `outputPath`, `duration` (optional)

### `stream_video`
Streams video frames from the simulator.
- **Parameters:** `udid`

### `open_url`
Opens a URL in the simulator (Safari/Deep Link).
- **Parameters:** `udid`, `url`

### `install_app`
Installs a .app or .ipa file.
- **Parameters:** `udid`, `path`

### `launch_app`
Launches an app by Bundle ID.
- **Parameters:** `udid`, `bundleId`

### `terminate_app`
Terminates a running app.
- **Parameters:** `udid`, `bundleId`

### `uninstall_app`
Uninstalls an app.
- **Parameters:** `udid`, `bundleId`

### `button`
Simulates hardware button presses.
- **Supported buttons:** `home`, `lock`, `side-button`, `siri`, `apple-pay`
- **Parameters:** `udid`, `button`

### `gesture`
Performs preset gestures.
- **Supported gestures:** `scroll-up/down/left/right`, `swipe-from-left/right/top/bottom-edge`
- **Parameters:** `udid`, `gesture`

---

## macOS Only (4)

### `list_apps`
Lists running macOS applications.

### `scroll`
Sends scroll wheel events.
- **Parameters:** `bundleId` or `appName`, `deltaX`, `deltaY`

### `menu_action`
Executes a menu bar action.
- **Parameters:** `bundleId` or `appName`, `menuPath`

### `get_focused_app`
Returns information about the currently focused app.

---

## Cross-Platform — iOS Simulator + macOS (15)

Target is specified using one of: `udid` (iOS), `bundleId` (macOS), or `appName` (macOS).

### `describe_ui`
Returns the accessibility tree.
- **Options:** pagination, filter, subtree, summary mode

### `search_ui`
Searches UI elements by text/ID/label.
- **Parameters:** `query`

### `tap`
Taps by coordinates or element ID/label.
- **Options:** double-click support

### `type_text`
Types text input.
- **Parameters:** `text`

### `swipe`
Performs a swipe gesture.
- **Parameters:** `startX`, `startY`, `endX`, `endY`, `duration` (optional)

### `key`
Sends an HID keycode.
- **Parameters:** `keycode` (0-255)

### `key_sequence`
Sends sequential keycodes.
- **Parameters:** `keycodes` (array)

### `key_combo`
Sends a modifier + key combination.
- **Parameters:** `modifiers`, `keycode`

### `touch`
Sends touch down/up events.
- **Parameters:** `x`, `y`, `action` (down/up)

### `right_click`
Right-clicks by ID/label or coordinates.

### `drag_drop`
Performs drag and drop.
- **Parameters:** `startX`, `startY`, `endX`, `endY`

### `clipboard`
Reads or writes the clipboard.
- **Parameters:** `action` (read/write), `text` (for write)

### `list_windows`
Lists app windows.

### `activate_app`
Brings an app to the foreground.

### `screenshot_app`
Captures an app window screenshot.
- **Parameters:** `bundleId`

---

## Utility (2)

### `baepsae_help`
Displays help information.

### `baepsae_version`
Displays version information.
