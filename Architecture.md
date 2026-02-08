# Architecture

## Overview

mcp-baepsae consists of two layers:

```
┌─────────────────────────────────────────┐
│         MCP Client (Claude, Codex, ...) │
└──────────────────┬──────────────────────┘
                   │ stdio (JSON-RPC)
┌──────────────────▼──────────────────────┐
│         TypeScript MCP Server           │
│         (src/index.ts)                  │
│  - MCP protocol handling                │
│  - Tool definitions & param validation  │
│  - Process management & timeout         │
└──────────────────┬──────────────────────┘
                   │ subprocess (spawn)
┌──────────────────▼──────────────────────┐
│         Swift Native Bridge             │
│         (native/Sources/main.swift)     │
│  - macOS Accessibility API              │
│  - iOS Simulator control (simctl)       │
│  - UI element traversal & manipulation  │
└─────────────────────────────────────────┘
```

## Project Structure

```
mcp-baepsae/
├── src/
│   └── index.ts            # MCP server (TypeScript) — ~1100 lines
├── native/
│   ├── Package.swift       # Swift package definition
│   └── Sources/
│       └── main.swift      # Native binary — ~1830 lines
├── scripts/
│   └── install.sh          # MCP client auto-install script
├── tests/
│   ├── mcp.contract.test.mjs  # Contract tests
│   └── mcp.real.test.mjs      # Real simulator tests
├── dist/                   # Built JS output
├── server.json             # MCP server metadata
├── package.json
└── tsconfig.json
```

## Communication Flow

1. **MCP Client** sends JSON-RPC messages via stdio
2. **TypeScript server** (`@modelcontextprotocol/sdk`) parses the request
3. Parameters are validated with `zod`
4. **Native binary** is executed via `spawn` with subcommands and arguments
5. Results are parsed and returned as MCP responses

## Native Binary Subcommands

| Subcommand | Function |
|---|---|
| `describe-ui` | Accessibility tree traversal |
| `search-ui` | UI element search |
| `tap` | Coordinate/ID-based tap |
| `type` | Text input |
| `swipe` | Swipe gesture |
| `key` / `key-sequence` / `key-combo` | Keyboard input |
| `screenshot` / `screenshot-app` | Screen capture |
| `record-video` / `stream-video` | Video recording/streaming |
| ... | Other UI automation commands |

## Tech Stack

- **TypeScript** + `@modelcontextprotocol/sdk` — MCP protocol implementation
- **zod** — Runtime schema validation
- **Swift 6** — macOS Accessibility API native bridge
- **Node.js 18+** — Server runtime
