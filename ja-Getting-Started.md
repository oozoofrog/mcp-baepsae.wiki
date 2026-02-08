# はじめに

## 前提条件

| 要件 | 最小バージョン |
|---|---|
| macOS | 14+ |
| Xcode + iOS Simulator | 最新版を推奨 |
| Node.js | 18+ |
| Swift | 6+ |

## インストール

### オプションA: npm（最も簡単）

```bash
# インストールせずに直接実行
npx mcp-baepsae@latest

# またはグローバルにインストール
npm install -g mcp-baepsae
```

> macOSでは、インストール時にSwiftネイティブバイナリが自動的にビルドされます。Swiftが利用できない場合でも、simctlベースの機能でサーバーは動作します。

### オプションB: ソースからビルド

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## 権限

**アクセシビリティ権限が必要です** UI自動化機能（`describe_ui`、IDによる`tap`など）を使用する場合に必要です。

1. **システム設定** > **プライバシーとセキュリティ** > **アクセシビリティ**を開く
2. ターミナル（Terminal、iTerm2、VSCode）またはコマンド実行環境（`node`、`openclaw`）を有効にする
3. アプリが表示されていない場合は、`+`をクリックして手動で追加する

## クイックスタート

インストール後、MCPクライアントに登録します：

```bash
# すべてのサポートされているクライアントに一度に登録
bash scripts/install.sh --tool all
```

クライアントごとの詳細な手順については、[[ja-MCP-Client-Setup]]を参照してください。

## ビルドコマンド

```bash
npm run build       # TypeScript + Swiftネイティブバイナリをビルド
npm test            # コントラクト/統合テスト
npm run test:real   # 実際のシミュレーターでのスモークテスト（起動済みシミュレーターが必要）
npm run verify      # test + test:realを実行
```
