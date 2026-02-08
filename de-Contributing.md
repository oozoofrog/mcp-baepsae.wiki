# Beitragen

Vielen Dank für Ihren Beitrag zu mcp-baepsae! 🐦

## Entwicklungsumgebung einrichten

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## Kompilieren

```bash
npm run build          # Vollständiger Build TypeScript + Swift
npm run build:ts       # Nur TypeScript
npm run build:native   # Nur Swift nativ
npm run dev            # TypeScript Watch-Modus
```

## Testen

```bash
npm test               # Vertragstests
npm run test:real      # Tests mit echtem Simulator (Start erforderlich)
npm run verify         # Vollständige Testsuite
```

## Neues Werkzeug hinzufügen

1. **TypeScript-Server** (`src/index.ts`): `zod`-Schema definieren → MCP-Werkzeug registrieren → Nativen Aufruf
2. **Swift nativ** (`native/Sources/main.swift`): Unterbefehl implementieren
3. **Tests** hinzufügen: Vertrags- + Realtests
4. **Dokumentation** aktualisieren: README + Wiki

## Pull Request

1. Forken und Feature-Branch erstellen
2. Mit `npm run verify` sicherstellen, dass alle Tests bestehen
3. Änderungen und Testergebnisse in der PR beschreiben

## Lizenz

MIT License
