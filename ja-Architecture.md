# アーキテクチャ

## 概要

mcp-baepsaeは2つのレイヤーで構成されています：

```
┌─────────────────────────────────────────┐
│         MCP Client (Claude, Codex, ...) │
└──────────────────┬──────────────────────┘
                   │ stdio (JSON-RPC)
┌──────────────────▼──────────────────────┐
│         TypeScript MCP Server           │
│         (src/index.ts)                  │
│  - MCPプロトコル処理                     │
│  - ツール定義とパラメータ検証             │
│  - プロセス管理とタイムアウト             │
└──────────────────┬──────────────────────┘
                   │ subprocess (spawn)
┌──────────────────▼──────────────────────┐
│         Swift Native Bridge             │
│         (native/Sources/main.swift)     │
│  - macOS Accessibility API              │
│  - iOSシミュレーター制御（simctl）        │
│  - UI要素のトラバーサルと操作             │
└─────────────────────────────────────────┘
```

## プロジェクト構造

```
mcp-baepsae/
├── src/
│   └── index.ts            # MCPサーバー（TypeScript） — 約1100行
├── native/
│   ├── Package.swift       # Swiftパッケージ定義
│   └── Sources/
│       └── main.swift      # ネイティブバイナリ — 約1830行
├── scripts/
│   └── install.sh          # MCPクライアント自動インストールスクリプト
├── tests/
│   ├── mcp.contract.test.mjs  # コントラクトテスト
│   └── mcp.real.test.mjs      # 実シミュレーターテスト
├── dist/                   # ビルド済みJS出力
├── server.json             # MCPサーバーメタデータ
├── package.json
└── tsconfig.json
```

## 通信フロー

1. **MCPクライアント**がstdio経由でJSON-RPCメッセージを送信
2. **TypeScriptサーバー**（`@modelcontextprotocol/sdk`）がリクエストを解析
3. パラメータを`zod`で検証
4. **ネイティブバイナリ**をサブコマンドと引数で`spawn`経由で実行
5. 結果を解析してMCPレスポンスとして返す

## ネイティブバイナリサブコマンド

| サブコマンド | 機能 |
|---|---|
| `describe-ui` | アクセシビリティツリーのトラバーサル |
| `search-ui` | UI要素の検索 |
| `tap` | 座標/IDベースのタップ |
| `type` | テキスト入力 |
| `swipe` | スワイプジェスチャー |
| `key` / `key-sequence` / `key-combo` | キーボード入力 |
| `screenshot` / `screenshot-app` | 画面キャプチャ |
| `record-video` / `stream-video` | ビデオ録画/ストリーミング |
| ... | その他のUI自動化コマンド |

## 技術スタック

- **TypeScript** + `@modelcontextprotocol/sdk` — MCPプロトコル実装
- **zod** — ランタイムスキーマ検証
- **Swift 6** — macOS Accessibility APIネイティブブリッジ
- **Node.js 18+** — サーバーランタイム
