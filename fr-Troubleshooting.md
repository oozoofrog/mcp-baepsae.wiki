# Dépannage

## Problèmes courants

### `Invalid environment variable format` (configuration Claude)

**Cause :** Format de variable d'environnement incorrect.

**Solution :**
```bash
# Utiliser le dernier install.sh
bash scripts/install.sh --tool claude-code

# Ou spécifier le format correct manuellement
claude mcp add --env="BAEPSAE_NATIVE_PATH=/path/to/binary" baepsae -- node /path/to/dist/index.js
```

### Erreur `Missing native binary`

**Cause :** Le binaire natif Swift n'a pas été construit.

**Solution :**
```bash
npm run build
# Vérifier
ls native/.build/release/baepsae-native
```

### OpenCode n'affiche pas `baepsae`

**Solution :**
```bash
bash scripts/install.sh --tool opencode --skip-install --skip-build
# Vérifier le fichier de configuration
cat ~/.config/opencode/opencode.json
```

### Copilot ne s'enregistre pas automatiquement

**Cause :** Copilot MCP fonctionne en mode interactif/basé sur une session.

**Solution :**
```bash
bash scripts/install.sh --tool copilot --interactive
```

### Le test de fumée réel est ignoré

**Cause :** Aucun simulateur iOS démarré n'est disponible.

**Solution :**
```bash
# Démarrer d'abord un simulateur, puis exécuter les tests
xcrun simctl boot "iPhone 16"
npm run test:real
```

### Erreurs de permission d'accessibilité

Lorsque les outils d'automatisation de l'interface comme `describe_ui` ou `tap` ne fonctionnent pas :

1. Ouvrir **Réglages Système** > **Confidentialité et sécurité** > **Accessibilité**
2. Activer votre application de terminal (Terminal, iTerm2, VSCode, etc.)
3. Si l'application n'est pas listée, cliquer sur `+` pour l'ajouter manuellement
4. Redémarrer le terminal après l'ajout

### Erreurs de timeout

Le timeout par défaut est de 30 secondes. `describe_ui` peut être lent sur les applications complexes.

**Conseils :**
- Utiliser les options de filtre/pagination avec `describe_ui`
- Utiliser le mode sous-arbre pour interroger uniquement des zones spécifiques

## Diagnostic de l'environnement

```bash
# Vérifier les dépendances et l'état de l'environnement
bash scripts/install.sh --tool all --doctor
```

## Signaler des problèmes

Si votre problème n'est pas résolu, veuillez le signaler sur [GitHub Issues](https://github.com/oozoofrog/mcp-baepsae/issues).

Incluez les informations suivantes :
- Version de macOS
- Version de Node.js (`node --version`)
- Version de Swift (`swift --version`)
- Message d'erreur complet
- Client MCP utilisé
