# Werkzeug-Referenz

mcp-baepsae bietet insgesamt **32 MCP-Werkzeuge**, nach Plattform sortiert.

---

## Nur iOS Simulator (11)

| Werkzeug | Beschreibung |
|---|---|
| `list_simulators` | Verfügbare iOS-Simulatoren auflisten |
| `screenshot` | Simulator-Bildschirm erfassen |
| `record_video` | Simulator-Bildschirm aufzeichnen |
| `stream_video` | Videoframes streamen |
| `open_url` | URL öffnen (Safari/Deep Link) |
| `install_app` | .app oder .ipa installieren |
| `launch_app` | App per Bundle ID starten |
| `terminate_app` | Laufende App beenden |
| `uninstall_app` | App deinstallieren |
| `button` | Hardware-Tasten (home, lock, side, siri, apple-pay) |
| `gesture` | Vordefinierte Gesten (scroll, swipe-edge) |

## Nur macOS (4)

| Werkzeug | Beschreibung |
|---|---|
| `list_apps` | Laufende macOS-Apps auflisten |
| `scroll` | Scroll-Rad-Ereignisse |
| `menu_action` | Menüleisten-Aktion ausführen |
| `get_focused_app` | Info zur fokussierten App |

## Plattformübergreifend — iOS Simulator + macOS (15)

| Werkzeug | Beschreibung |
|---|---|
| `describe_ui` | Barrierefreiheitsbaum (Paginierung, Filter, Unterbaum, Zusammenfassung) |
| `search_ui` | UI-Elemente nach Text/ID/Label suchen |
| `tap` | Per Koordinaten oder ID/Label tippen (Doppelklick unterstützt) |
| `type_text` | Texteingabe |
| `swipe` | Wischgeste |
| `key` | HID-Tastencode-Eingabe |
| `key_sequence` | Sequenzielle Tastencode-Eingabe |
| `key_combo` | Modifikatortaste + Tastenkombination |
| `touch` | Touch Down/Up-Ereignisse |
| `right_click` | Rechtsklick per ID/Label oder Koordinaten |
| `drag_drop` | Drag & Drop |
| `clipboard` | Zwischenablage lesen/schreiben |
| `list_windows` | App-Fenster auflisten |
| `activate_app` | App in den Vordergrund bringen |
| `screenshot_app` | App-Fenster erfassen |

## Hilfsprogramme (2)

| Werkzeug | Beschreibung |
|---|---|
| `baepsae_help` | Hilfsinformationen |
| `baepsae_version` | Versionsinformationen |
