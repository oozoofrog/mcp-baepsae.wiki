# Référence des outils

mcp-baepsae fournit un total de **32 outils MCP**, organisés par plateforme.

---

## Simulateur iOS uniquement (11)

### `list_simulators`
Liste les simulateurs iOS disponibles.

### `screenshot`
Capture l'écran du simulateur.
- **Paramètres :** `udid` (UDID du simulateur)

### `record_video`
Enregistre l'écran du simulateur.
- **Paramètres :** `udid`, `outputPath`, `duration` (optionnel)

### `stream_video`
Diffuse les images vidéo du simulateur.
- **Paramètres :** `udid`

### `open_url`
Ouvre une URL dans le simulateur (Safari/Deep Link).
- **Paramètres :** `udid`, `url`

### `install_app`
Installe un fichier .app ou .ipa.
- **Paramètres :** `udid`, `path`

### `launch_app`
Lance une application par Bundle ID.
- **Paramètres :** `udid`, `bundleId`

### `terminate_app`
Termine une application en cours d'exécution.
- **Paramètres :** `udid`, `bundleId`

### `uninstall_app`
Désinstalle une application.
- **Paramètres :** `udid`, `bundleId`

### `button`
Simule les pressions de boutons matériels.
- **Boutons pris en charge :** `home`, `lock`, `side-button`, `siri`, `apple-pay`
- **Paramètres :** `udid`, `button`

### `gesture`
Effectue des gestes prédéfinis.
- **Gestes pris en charge :** `scroll-up/down/left/right`, `swipe-from-left/right/top/bottom-edge`
- **Paramètres :** `udid`, `gesture`

---

## macOS uniquement (4)

### `list_apps`
Liste les applications macOS en cours d'exécution.

### `scroll`
Envoie des événements de molette de défilement.
- **Paramètres :** `bundleId` ou `appName`, `deltaX`, `deltaY`

### `menu_action`
Exécute une action de barre de menu.
- **Paramètres :** `bundleId` ou `appName`, `menuPath`

### `get_focused_app`
Retourne les informations sur l'application actuellement active.

---

## Multi-plateforme — Simulateur iOS + macOS (15)

La cible est spécifiée en utilisant l'un des : `udid` (iOS), `bundleId` (macOS), ou `appName` (macOS).

### `describe_ui`
Retourne l'arbre d'accessibilité.
- **Options :** pagination, filtre, sous-arbre, mode résumé

### `search_ui`
Recherche des éléments d'interface par texte/ID/label.
- **Paramètres :** `query`

### `tap`
Tape par coordonnées ou ID/label d'élément.
- **Options :** support du double-clic

### `type_text`
Saisit du texte.
- **Paramètres :** `text`

### `swipe`
Effectue un geste de balayage.
- **Paramètres :** `startX`, `startY`, `endX`, `endY`, `duration` (optionnel)

### `key`
Envoie un code de touche HID.
- **Paramètres :** `keycode` (0-255)

### `key_sequence`
Envoie des codes de touche séquentiels.
- **Paramètres :** `keycodes` (tableau)

### `key_combo`
Envoie une combinaison modificateur + touche.
- **Paramètres :** `modifiers`, `keycode`

### `touch`
Envoie des événements de toucher bas/haut.
- **Paramètres :** `x`, `y`, `action` (down/up)

### `right_click`
Clique droit par ID/label ou coordonnées.

### `drag_drop`
Effectue un glisser-déposer.
- **Paramètres :** `startX`, `startY`, `endX`, `endY`

### `clipboard`
Lit ou écrit dans le presse-papiers.
- **Paramètres :** `action` (read/write), `text` (pour write)

### `list_windows`
Liste les fenêtres d'application.

### `activate_app`
Met une application au premier plan.

### `screenshot_app`
Capture une capture d'écran de fenêtre d'application.
- **Paramètres :** `bundleId`

---

## Utilitaire (2)

### `baepsae_help`
Affiche les informations d'aide.

### `baepsae_version`
Affiche les informations de version.
