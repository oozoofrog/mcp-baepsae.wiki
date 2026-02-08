# コントリビューションガイド

mcp-baepsaeへの貢献ありがとうございます！🐦

## 開発環境セットアップ

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## ビルド

```bash
npm run build          # TypeScript + Swiftフルビルド
npm run build:ts       # TypeScriptのみ
npm run build:native   # Swiftネイティブのみ
npm run dev            # TypeScriptウォッチモード
```

## テスト

```bash
npm test               # コントラクトテスト
npm run test:real      # 実機シミュレーターテスト（起動が必要）
npm run verify         # 全テスト実行
```

## 新しいツールの追加

1. **TypeScriptサーバー** (`src/index.ts`): `zod`スキーマ定義 → MCPツール登録 → ネイティブ呼び出し
2. **Swiftネイティブ** (`native/Sources/main.swift`): サブコマンド実装
3. **テスト**追加: コントラクト + 実機テスト
4. **ドキュメント**更新: README + Wiki

## Pull Request

1. Forkしてfeatureブランチを作成
2. `npm run verify`でテスト通過を確認
3. PRの説明に変更内容とテスト結果を記載

## ライセンス

MIT License
