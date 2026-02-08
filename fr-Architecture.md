# Architecture

## Vue d'ensemble

mcp-baepsae se compose de deux couches :

```
┌─────────────────────────────────────────┐
│         MCP Client (Claude, Codex, ...) │
└──────────────────┬──────────────────────┘
                   │ stdio (JSON-RPC)
┌──────────────────▼──────────────────────┐
│         TypeScript MCP Server           │
│         (src/index.ts)                  │
│  - Gestion du protocole MCP             │
│  - Définitions d'outils et validation   │
│    des paramètres                       │
│  - Gestion de processus et timeout      │
└──────────────────┬──────────────────────┘
                   │ subprocess (spawn)
┌──────────────────▼──────────────────────┐
│         Swift Native Bridge             │
│         (native/Sources/main.swift)     │
│  - API d'accessibilité macOS            │
│  - Contrôle du simulateur iOS (simctl)  │
│  - Parcours et manipulation d'éléments  │
│    d'interface utilisateur              │
└─────────────────────────────────────────┘
```

## Structure du projet

```
mcp-baepsae/
├── src/
│   └── index.ts            # Serveur MCP (TypeScript) — ~1100 lignes
├── native/
│   ├── Package.swift       # Définition du package Swift
│   └── Sources/
│       └── main.swift      # Binaire natif — ~1830 lignes
├── scripts/
│   └── install.sh          # Script d'auto-installation client MCP
├── tests/
│   ├── mcp.contract.test.mjs  # Tests de contrat
│   └── mcp.real.test.mjs      # Tests de simulateur réel
├── dist/                   # Sortie JS construite
├── server.json             # Métadonnées du serveur MCP
├── package.json
└── tsconfig.json
```

## Flux de communication

1. Le **client MCP** envoie des messages JSON-RPC via stdio
2. Le **serveur TypeScript** (`@modelcontextprotocol/sdk`) analyse la requête
3. Les paramètres sont validés avec `zod`
4. Le **binaire natif** est exécuté via `spawn` avec des sous-commandes et des arguments
5. Les résultats sont analysés et renvoyés en tant que réponses MCP

## Sous-commandes du binaire natif

| Sous-commande | Fonction |
|---|---|
| `describe-ui` | Parcours de l'arbre d'accessibilité |
| `search-ui` | Recherche d'éléments d'interface |
| `tap` | Tape basé sur coordonnées/ID |
| `type` | Saisie de texte |
| `swipe` | Geste de balayage |
| `key` / `key-sequence` / `key-combo` | Saisie clavier |
| `screenshot` / `screenshot-app` | Capture d'écran |
| `record-video` / `stream-video` | Enregistrement/diffusion vidéo |
| ... | Autres commandes d'automatisation UI |

## Pile technologique

- **TypeScript** + `@modelcontextprotocol/sdk` — Implémentation du protocole MCP
- **zod** — Validation de schéma à l'exécution
- **Swift 6** — Pont natif API d'accessibilité macOS
- **Node.js 18+** — Environnement d'exécution du serveur
