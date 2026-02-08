# Contribution

Merci de contribuer à mcp-baepsae ! 🐦

## Configuration de développement

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## Structure du projet

- `src/index.ts` — Serveur MCP TypeScript (définitions d'outils, validation de paramètres, gestion de processus)
- `native/Sources/main.swift` — Binaire natif Swift (API d'accessibilité, simctl)
- `scripts/install.sh` — Script d'installation du client MCP
- `tests/` — Tests de contrat et d'intégration

## Flux de travail de développement

### Construction

```bash
npm run build          # Construction complète (TypeScript + Swift)
npm run build:ts       # TypeScript uniquement
npm run build:native   # Swift natif uniquement
npm run dev            # Mode de surveillance TypeScript
```

### Tests

```bash
npm test               # Tests de contrat
npm run test:real      # Tests de simulateur réel (nécessite un sim démarré)
npm run verify         # Suite de tests complète
```

### Ajouter un nouvel outil

1. **Serveur TypeScript** (`src/index.ts`) :
   - Définir les paramètres avec un schéma `zod`
   - Enregistrer l'outil MCP
   - Ajouter la logique d'invocation de sous-commande du binaire natif

2. **Swift natif** (`native/Sources/main.swift`) :
   - Implémenter la nouvelle sous-commande
   - Intégrer avec l'API d'accessibilité ou simctl

3. **Ajouter des tests** :
   - Test de contrat dans `tests/mcp.contract.test.mjs`
   - Test réel dans `tests/mcp.real.test.mjs`

4. **Mettre à jour la documentation** :
   - `README.md` / `README-KR.md`
   - Wiki Tool Reference

## Style de code

- TypeScript : Suivre les paramètres `tsconfig.json` du projet
- Swift : Utiliser le modèle de concurrence Swift 6
- La validation des paramètres doit utiliser `zod`

## Pull Requests

1. Fork et créer une branche de fonctionnalité
2. S'assurer que tous les tests passent avec `npm run verify`
3. Inclure une description des changements et des résultats de test dans votre PR

## Licence

Licence MIT — les contributions sont soumises à la même licence.
