# 使用例

## iOSシミュレーター自動化

### シミュレーター一覧

```javascript
list_simulators({})
```

### URLを開く

```javascript
open_url({ udid: "SIMULATOR_UDID", url: "https://m.naver.com" })
```

### アプリ管理

```javascript
// アプリのインストール
install_app({ udid: "...", path: "/path/to/App.app" })

// Safariを起動
launch_app({ udid: "...", bundleId: "com.apple.mobilesafari" })

// Safariを終了
terminate_app({ udid: "...", bundleId: "com.apple.mobilesafari" })
```

### UI探索と操作

```javascript
// アクセシビリティツリーの取得
describe_ui({ udid: "..." })

// UI要素の検索
search_ui({ udid: "...", query: "Login" })

// 要素をタップ
tap({ udid: "...", elementId: "login_button" })

// テキスト入力
type_text({ udid: "...", text: "hello@example.com" })
```

---

## macOSアプリ自動化

### 実行中のアプリ一覧

```javascript
list_apps({})
```

### アプリスクリーンショット

```javascript
screenshot_app({ bundleId: "com.apple.Safari" })
```

### メニューアクション実行

```javascript
menu_action({ bundleId: "com.apple.Safari", menuPath: "File > New Window" })
```

---

## クロスプラットフォーム操作

### クリップボード

```javascript
// 読み取り
clipboard({ udid: "...", action: "read" })

// 書き込み
clipboard({ bundleId: "com.apple.TextEdit", action: "write", text: "Hello!" })
```

### キーボードショートカット

```javascript
// Cmd+C（コピー）
key_combo({ bundleId: "com.apple.TextEdit", modifiers: ["command"], keycode: 8 })
```
