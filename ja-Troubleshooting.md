# トラブルシューティング

## よくある問題

### `Missing native binary` エラー

**原因:** Swiftネイティブバイナリがビルドされていない

```bash
npm run build
ls native/.build/release/baepsae-native
```

### アクセシビリティ権限エラー

`describe_ui`や`tap`などのUI自動化ツールが動作しない場合：

1. **システム設定** > **プライバシーとセキュリティ** > **アクセシビリティ**
2. ターミナルアプリを有効化
3. アプリがない場合は`+`で手動追加
4. 追加後、ターミナルを再起動

### タイムアウトエラー

デフォルトタイムアウトは30秒です。`describe_ui`でフィルター/ページネーションオプションやサブツリーモードを使用してください。

### OpenCodeで`baepsae`が表示されない

```bash
bash scripts/install.sh --tool opencode --skip-install --skip-build
cat ~/.config/opencode/opencode.json
```

### スモークテストがスキップされる

**原因:** 起動済みのiOSシミュレーターがない

```bash
xcrun simctl boot "iPhone 16"
npm run test:real
```

## 環境診断

```bash
bash scripts/install.sh --tool all --doctor
```

## 問題の報告

解決しない場合は[GitHub Issues](https://github.com/oozoofrog/mcp-baepsae/issues)に報告してください。

含める情報: macOSバージョン、Node.jsバージョン、Swiftバージョン、エラーメッセージ、使用中のMCPクライアント
