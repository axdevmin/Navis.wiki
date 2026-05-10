Navis est un projet personnel. Si vous souhaitez contribuer :

1. Forkez le dépôt : [https://github.com/axdevmin/Navis](https://github.com/axdevmin/Navis)
2. Créez une branche pour votre modification
3. Soumettez une Pull Request

Les fichiers du wiki sont dans le dossier `wiki/` du dépôt principal.

Pour modifier le wiki, vous pouvez aussi cloner le dépôt wiki :
```bash
git clone https://github.com/axdevmin/Navis.wiki.git
```

## Développement

Voir la page [Installation](Installation) pour les instructions de configuration en développement.

```bash
npm install
npm run setup

# Terminal 1
npm run start:server:dev

# Terminal 2
npm run start:frontend:dev
```

## Tests

```bash
npm test
npm run eslint
```

Avant de soumettre une PR, assurez-vous que les tests passent et que le lint est propre.
