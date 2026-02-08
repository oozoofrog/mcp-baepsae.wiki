# Beispiele

## iOS Simulator-Automatisierung

### Simulatoren auflisten

```javascript
list_simulators({})
```

### URL öffnen

```javascript
open_url({ udid: "SIMULATOR_UDID", url: "https://m.naver.com" })
```

### App-Verwaltung

```javascript
// App installieren
install_app({ udid: "...", path: "/path/to/App.app" })

// Safari starten
launch_app({ udid: "...", bundleId: "com.apple.mobilesafari" })

// Safari beenden
terminate_app({ udid: "...", bundleId: "com.apple.mobilesafari" })
```

### UI-Erkundung und Interaktion

```javascript
// Barrierefreiheitsbaum abrufen
describe_ui({ udid: "..." })

// UI-Elemente suchen
search_ui({ udid: "...", query: "Login" })

// Element antippen
tap({ udid: "...", elementId: "login_button" })

// Text eingeben
type_text({ udid: "...", text: "hello@example.com" })
```

---

## macOS-App-Automatisierung

### Laufende Apps auflisten

```javascript
list_apps({})
```

### App-Screenshot

```javascript
screenshot_app({ bundleId: "com.apple.Safari" })
```

### Menüaktion ausführen

```javascript
menu_action({ bundleId: "com.apple.Safari", menuPath: "File > New Window" })
```

---

## Plattformübergreifende Operationen

### Zwischenablage

```javascript
// Lesen
clipboard({ udid: "...", action: "read" })

// Schreiben
clipboard({ bundleId: "com.apple.TextEdit", action: "write", text: "Hello!" })
```

### Tastenkombinationen

```javascript
// Cmd+C (Kopieren)
key_combo({ bundleId: "com.apple.TextEdit", modifiers: ["command"], keycode: 8 })
```
