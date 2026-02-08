# Erste Schritte

## Voraussetzungen

| Anforderung | Mindestversion |
|---|---|
| macOS | 14+ |
| Xcode + iOS Simulator | Neueste Version empfohlen |
| Node.js | 18+ |
| Swift | 6+ |

## Installation

### Option A: npm (am einfachsten)

```bash
# Direkt ausführen ohne Installation
npx mcp-baepsae@latest

# Oder global installieren
npm install -g mcp-baepsae
```

> Unter macOS wird das native Swift-Binary bei der Installation automatisch kompiliert. Auch ohne Swift funktionieren die simctl-basierten Funktionen.

### Option B: Aus dem Quellcode kompilieren

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## Berechtigungen

**Bedienungshilfen-Berechtigung ist erforderlich** für UI-Automatisierungsfunktionen (`describe_ui`, `tap` per ID).

1. **Systemeinstellungen** > **Datenschutz & Sicherheit** > **Bedienungshilfen**
2. Ihr Terminal (Terminal, iTerm2, VSCode) oder den Befehlsausführer (`node`, `openclaw`) aktivieren
3. Falls die App nicht aufgelistet ist, `+` klicken und manuell hinzufügen

## Schnellstart

Nach der Installation beim MCP-Client registrieren:

```bash
# Für alle unterstützten Clients auf einmal registrieren
bash scripts/install.sh --tool all
```

Detaillierte Anweisungen pro Client finden Sie unter [[Client-Einrichtung｜de-MCP-Client-Setup]].

## Build-Befehle

```bash
npm run build       # TypeScript + natives Swift-Binary kompilieren
npm test            # Vertragstests/Integrationstests
npm run test:real   # Smoketest mit echtem Simulator (gestarteter Simulator erforderlich)
npm run verify      # test + test:real ausführen
```
