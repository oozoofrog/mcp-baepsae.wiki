# Fehlerbehebung

## Häufige Probleme

### Fehler `Missing native binary`

**Ursache:** Das native Swift-Binary wurde nicht kompiliert.

```bash
npm run build
ls native/.build/release/baepsae-native
```

### Bedienungshilfen-Berechtigungsfehler

Wenn UI-Automatisierungswerkzeuge (`describe_ui`, `tap`) nicht funktionieren:

1. **Systemeinstellungen** > **Datenschutz & Sicherheit** > **Bedienungshilfen**
2. Terminal-App aktivieren
3. Falls nicht aufgelistet, `+` klicken und manuell hinzufügen
4. Terminal nach dem Hinzufügen neu starten

### Timeout-Fehler

Das Standard-Timeout beträgt 30 Sekunden. Verwenden Sie Filter-/Paginierungsoptionen oder den Unterbaum-Modus bei `describe_ui`.

### `baepsae` wird in OpenCode nicht angezeigt

```bash
bash scripts/install.sh --tool opencode --skip-install --skip-build
cat ~/.config/opencode/opencode.json
```

### Smoketest wird übersprungen

**Ursache:** Kein iOS-Simulator gestartet.

```bash
xcrun simctl boot "iPhone 16"
npm run test:real
```

## Umgebungsdiagnose

```bash
bash scripts/install.sh --tool all --doctor
```

## Problem melden

Bitte melden Sie es auf [GitHub Issues](https://github.com/oozoofrog/mcp-baepsae/issues).

Anzugeben: macOS-Version, Node.js-Version, Swift-Version, vollständige Fehlermeldung, verwendeter MCP-Client
