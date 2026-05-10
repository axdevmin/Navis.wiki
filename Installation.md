L'installation de Navis se fait via Git et npm, ou via Docker.

## Prérequis

- Node.js 20 (voir `.nvmrc`)
- npm (fourni avec Node.js)
- Git

## Installation depuis les sources

```bash
git clone https://github.com/axdevmin/Navis.git
cd Navis
nvm use       # ou utilisez Node.js 20
npm install
npm run setup # génère le schéma GraphQL + les types Relay
```

## Configuration

Les variables d'environnement suivantes sont disponibles :

| Variable | Défaut | Description |
|----------|--------|-------------|
| `PORT` | `3000` | Port du serveur |
| `HOST` | `0.0.0.0` | Adresse d'écoute |
| `DM_PASSWORD` | (aucun) | Mot de passe pour l'interface MJ (désactivé si non défini) |
| `PC_PASSWORD` | (aucun) | Mot de passe pour l'interface joueurs (désactivé si non défini) |
| `PUBLIC_URL` | `""` | URL de base pour les configurations avec reverse proxy |
| `DATA_DIRECTORY` | défaut plateforme | Chemin vers le répertoire de données persistant |
| `NODE_ENV` | - | Mettre à `production` en production |

## Développement

Deux terminaux sont nécessaires :

```bash
# Terminal 1 — Serveur backend (port 3000)
npm run start:server:dev

# Terminal 2 — Frontend (port 4000, proxy vers 3000)
npm run start:frontend:dev
```

Accédez à `http://localhost:4000` (joueurs) ou `http://localhost:4000/mj` (MJ).

## Production

```bash
npm run build                    # Build frontend + backend
npm start                        # Lance le serveur de production
```

Le serveur écoute sur `http://0.0.0.0:3000`.

## Docker

Une image Docker multi-architecture (x64 et arm) est disponible :

```bash
docker pull votre-user/navis:latest
docker run -e DM_PASSWORD=<password> -e PC_PASSWORD=<password> \
  -p <PORT>:3000 \
  -v <DATA_DIR>:/usr/src/app/data \
  -d votre-user/navis:latest
```

- Remplacez `<password>` par vos mots de passe.
- `<PORT>` est le port exposé.
- `<DATA_DIR>` est le chemin absolu sur l'hôte pour les données persistantes.

### Docker Compose

```yaml
version: '3'
services:
  navis:
    image: votre-user/navis:latest
    container_name: navis
    environment:
      - DM_PASSWORD=<password>
      - PC_PASSWORD=<password>
    volumes:
      - <DATA_DIR>:/usr/src/app/data
    ports:
      - <PORT>:3000
```

## Commandes principales

| Commande | Description |
|----------|-------------|
| `npm run start:server:dev` | Démarre le backend en mode dev (port 3000) |
| `npm run start:frontend:dev` | Démarre le frontend Vite (port 4000) |
| `npm run build` | Build frontend + backend |
| `npm run build:frontend` | Build frontend uniquement |
| `npm run build:backend` | Build backend uniquement |
| `npm start` | Démarre le serveur de production |
| `npm run setup` | Génère le schéma GraphQL + compile Relay |
| `npm run write-schema` | Régénère `type-definitions.graphql` |
| `npm run relay-compiler` | Compile les fragments Relay GraphQL |
| `npm test` | Lance les tests Jest |
| `npm run eslint` | Lint les fichiers JS/TS |
