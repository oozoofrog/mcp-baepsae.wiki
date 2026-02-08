# Démarrage

## Prérequis

| Exigence | Version minimale |
|---|---|
| macOS | 14+ |
| Xcode + iOS Simulator | Dernière version recommandée |
| Node.js | 18+ |
| Swift | 6+ |

## Installation

### Option A : npm (le plus simple)

```bash
# Exécuter directement sans installer
npx mcp-baepsae@latest

# Ou installer globalement
npm install -g mcp-baepsae
```

> Sur macOS, le binaire natif Swift est construit automatiquement lors de l'installation. Si Swift n'est pas disponible, le serveur fonctionne toujours avec les fonctionnalités basées sur simctl.

### Option B : Construire depuis la source

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## Permissions

**L'autorisation d'accessibilité est requise** pour les fonctionnalités d'automatisation de l'interface utilisateur (`describe_ui`, `tap` par ID).

1. Ouvrir **Réglages Système** > **Confidentialité et sécurité** > **Accessibilité**
2. Activer votre terminal (Terminal, iTerm2, VSCode) ou exécuteur de commandes (`node`, `openclaw`)
3. Si l'application est manquante, cliquer sur `+` et l'ajouter manuellement

## Démarrage rapide

Après l'installation, s'enregistrer avec votre client MCP :

```bash
# S'enregistrer pour tous les clients pris en charge en une seule fois
bash scripts/install.sh --tool all
```

Voir [[fr-MCP-Client-Setup]] pour des instructions détaillées par client.

## Commandes de construction

```bash
npm run build       # Construire TypeScript + binaire natif Swift
npm test            # Tests de contrat/intégration
npm run test:real   # Test de fumée sur simulateur réel (nécessite un simulateur démarré)
npm run verify      # Exécuter test + test:real
```
