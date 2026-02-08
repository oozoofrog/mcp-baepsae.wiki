# ツールリファレンス

mcp-baepsaeは合計**32個のMCPツール**を提供しており、プラットフォーム別に整理されています。

---

## iOSシミュレーター専用（11個）

### `list_simulators`
利用可能なiOSシミュレーターをリストします。

### `screenshot`
シミュレーター画面をキャプチャします。
- **パラメータ：** `udid`（シミュレーターUDID）

### `record_video`
シミュレーター画面を録画します。
- **パラメータ：** `udid`、`outputPath`、`duration`（オプション）

### `stream_video`
シミュレーターからビデオフレームをストリーミングします。
- **パラメータ：** `udid`

### `open_url`
シミュレーターでURLを開きます（Safari/ディープリンク）。
- **パラメータ：** `udid`、`url`

### `install_app`
.appまたは.ipaファイルをインストールします。
- **パラメータ：** `udid`、`path`

### `launch_app`
Bundle IDでアプリを起動します。
- **パラメータ：** `udid`、`bundleId`

### `terminate_app`
実行中のアプリを終了します。
- **パラメータ：** `udid`、`bundleId`

### `uninstall_app`
アプリをアンインストールします。
- **パラメータ：** `udid`、`bundleId`

### `button`
ハードウェアボタンの押下をシミュレートします。
- **サポートされているボタン：** `home`、`lock`、`side-button`、`siri`、`apple-pay`
- **パラメータ：** `udid`、`button`

### `gesture`
プリセットジェスチャーを実行します。
- **サポートされているジェスチャー：** `scroll-up/down/left/right`、`swipe-from-left/right/top/bottom-edge`
- **パラメータ：** `udid`、`gesture`

---

## macOS専用（4個）

### `list_apps`
実行中のmacOSアプリケーションをリストします。

### `scroll`
スクロールホイールイベントを送信します。
- **パラメータ：** `bundleId`または`appName`、`deltaX`、`deltaY`

### `menu_action`
メニューバーアクションを実行します。
- **パラメータ：** `bundleId`または`appName`、`menuPath`

### `get_focused_app`
現在フォーカスされているアプリの情報を返します。

---

## クロスプラットフォーム — iOSシミュレーター + macOS（15個）

ターゲットは次のいずれかで指定：`udid`（iOS）、`bundleId`（macOS）、または`appName`（macOS）。

### `describe_ui`
アクセシビリティツリーを返します。
- **オプション：** ページネーション、フィルター、サブツリー、サマリーモード

### `search_ui`
テキスト/ID/ラベルでUI要素を検索します。
- **パラメータ：** `query`

### `tap`
座標または要素ID/ラベルでタップします。
- **オプション：** ダブルクリックサポート

### `type_text`
テキスト入力を行います。
- **パラメータ：** `text`

### `swipe`
スワイプジェスチャーを実行します。
- **パラメータ：** `startX`、`startY`、`endX`、`endY`、`duration`（オプション）

### `key`
HIDキーコードを送信します。
- **パラメータ：** `keycode`（0-255）

### `key_sequence`
連続したキーコードを送信します。
- **パラメータ：** `keycodes`（配列）

### `key_combo`
修飾キー + キーの組み合わせを送信します。
- **パラメータ：** `modifiers`、`keycode`

### `touch`
タッチダウン/アップイベントを送信します。
- **パラメータ：** `x`、`y`、`action`（down/up）

### `right_click`
ID/ラベルまたは座標で右クリックします。

### `drag_drop`
ドラッグ&ドロップを実行します。
- **パラメータ：** `startX`、`startY`、`endX`、`endY`

### `clipboard`
クリップボードを読み取りまたは書き込みます。
- **パラメータ：** `action`（read/write）、`text`（writeの場合）

### `list_windows`
アプリウィンドウをリストします。

### `activate_app`
アプリを前面に表示します。

### `screenshot_app`
アプリウィンドウのスクリーンショットをキャプチャします。
- **パラメータ：** `bundleId`

---

## ユーティリティ（2個）

### `baepsae_help`
ヘルプ情報を表示します。

### `baepsae_version`
バージョン情報を表示します。
