## Système météo

Navis intègre un système météo en temps réel, synchronisé entre le MJ et les joueurs via GraphQL live queries.

### Météo disponible

| Type | Description |
|------|-------------|
| **Pluie** | Gouttes de pluie tombant en diagonale |
| **Tempête** | Pluie intense avec rafales |
| **Neige** | Flocons de neige descendant lentement |
| **Soleil** | Particules lumineuses / rayons de soleil |

### Contrôles

Depuis l'interface MJ, les contrôles météo permettent de :

1. Sélectionner le type de météo
2. Ajuster l'intensité (nombre de particules)
3. Modifier l'angle du vent (direction des particules)
4. Activer/désactiver la météo

### Synchronisation

- Les changements météo sont instantanément synchronisés avec tous les joueurs connectés
- La météo utilise le système de GraphQL live queries pour des mises à jour push en temps réel (pas de polling)
- Chaque joueur voit le même état météo que le MJ

### Notes techniques

- Le rendu utilise Three.js avec un système de particules (`src/weather-system.tsx`)
- Les types météo sont définis dans `src/weather-types.ts`
- Les mutations GraphQL sont gérées via les resolvers dans les modules serveur (fichiers `.ts` dans `server/graphql/`)
