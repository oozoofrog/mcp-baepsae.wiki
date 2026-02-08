# Architektur

## Überblick

mcp-baepsae besteht aus zwei Schichten:

```
┌─────────────────────────────────────────┐
│         MCP Client (Claude, Codex, ...) │
└──────────────────┬──────────────────────┘
                   │ stdio (JSON-RPC)
┌──────────────────▼──────────────────────┐
│         TypeScript MCP Server           │
│         (src/index.ts)                  │
│  - MCP-Protokollverarbeitung            │
│  - Werkzeugdefinitionen & Validierung   │
│  - Prozessverwaltung & Timeout          │
└──────────────────┬──────────────────────┘
                   │ subprocess (spawn)
┌──────────────────▼──────────────────────┐
│         Swift Native Bridge             │
│         (native/Sources/main.swift)     │
│  - macOS Accessibility API              │
│  - iOS Simulator-Steuerung (simctl)     │
│  - UI-Element-Traversierung & Bedienung │
└─────────────────────────────────────────┘
```

## Projektstruktur

```
mcp-baepsae/
├── src/
│   └── index.ts            # MCP-Server (TypeScript) — ~1100 Zeilen
├── native/
│   ├── Package.swift       # Swift-Paketdefinition
│   └── Sources/
│       └── main.swift      # Natives Binary — ~1830 Zeilen
├── scripts/
│   └── install.sh          # Auto-Installationsskript für MCP-Clients
├── tests/
│   ├── mcp.contract.test.mjs  # Vertragstests
│   └── mcp.real.test.mjs      # Tests mit echtem Simulator
├── dist/                   # Kompilierte JS-Ausgabe
├── server.json             # MCP-Server-Metadaten
├── package.json
└── tsconfig.json
```

## Technologie-Stack

- **TypeScript** + `@modelcontextprotocol/sdk` — MCP-Protokoll-Implementierung
- **zod** — Laufzeit-Schema-Validierung
- **Swift 6** — Native macOS Accessibility API-Bridge
- **Node.js 18+** — Server-Laufzeit
