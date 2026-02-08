# Exemples

## Automatisation du simulateur iOS

### Lister les simulateurs

```javascript
list_simulators({})
```

### Ouvrir une URL

```javascript
open_url({ udid: "SIMULATOR_UDID", url: "https://m.naver.com" })
```

### Gestion des applications

```javascript
// Installer une application
install_app({ udid: "...", path: "/path/to/App.app" })

// Lancer Safari
launch_app({ udid: "...", bundleId: "com.apple.mobilesafari" })

// Terminer Safari
terminate_app({ udid: "...", bundleId: "com.apple.mobilesafari" })

// Désinstaller une application
uninstall_app({ udid: "...", bundleId: "com.example.myapp" })
```

### Capture d'écran

```javascript
screenshot({ udid: "..." })
```

### Exploration et interaction de l'interface

```javascript
// Obtenir l'arbre d'accessibilité
describe_ui({ udid: "..." })

// Rechercher des éléments d'interface
search_ui({ udid: "...", query: "Login" })

// Taper sur un élément
tap({ udid: "...", elementId: "login_button" })

// Saisir du texte
type_text({ udid: "...", text: "hello@example.com" })
```

### Gestes

```javascript
// Balayage
swipe({ udid: "...", startX: 200, startY: 500, endX: 200, endY: 100 })

// Geste prédéfini
gesture({ udid: "...", gesture: "scroll-down" })
```

---

## Automatisation d'applications macOS

### Lister les applications en cours d'exécution

```javascript
list_apps({})
```

### Capture d'écran d'application

```javascript
screenshot_app({ bundleId: "com.apple.Safari" })
```

### Obtenir l'application active

```javascript
get_focused_app({})
```

### Exécuter une action de menu

```javascript
menu_action({ bundleId: "com.apple.Safari", menuPath: "File > New Window" })
```

### Faire défiler

```javascript
scroll({ bundleId: "com.apple.Safari", deltaY: -3 })
```

---

## Opérations multi-plateformes

### Presse-papiers

```javascript
// Lire
clipboard({ udid: "...", action: "read" })

// Écrire
clipboard({ bundleId: "com.apple.TextEdit", action: "write", text: "Hello!" })
```

### Glisser-déposer

```javascript
drag_drop({
  bundleId: "com.apple.Finder",
  startX: 100, startY: 200,
  endX: 400, endY: 200
})
```

### Raccourcis clavier

```javascript
// Cmd+C (copier)
key_combo({ bundleId: "com.apple.TextEdit", modifiers: ["command"], keycode: 8 })
```
