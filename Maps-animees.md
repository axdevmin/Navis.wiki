## Maps animées

Navis supporte les cartes animées en plus des images statiques.

### Types de médias supportés

| Type | Formats | Détection |
|------|---------|-----------|
| Images statiques | PNG, JPG, JPEG, WEBP | Automatique |
| GIFs animés | GIF | Automatique (vérification du flag animé) |
| Vidéos | MP4, WebM, OGG | Automatique (vérification du type MIME) |
| URLs YouTube | URL YouTube | Automatique (détection du pattern YouTube) |

### Utilisation

1. Ouvrez la **Médiathèque** depuis l'interface MJ
2. Importez votre fichier (image, GIF, vidéo) ou collez une URL YouTube
3. Navis détecte automatiquement le type de média et l'affiche correctement

### Comportement

- **GIF** : lecture en boucle
- **Vidéos (MP4/WebM/OGG)** : lecture en boucle, sans contrôles visibles
- **YouTube** : lecture en boucle, sans son, sans contrôles visibles, sans suggestions de vidéos

### Compatibilité

- Le brouillard de guerre animé fonctionne sur tous les types de médias
- La météo s'affiche par-dessus la carte quel que soit le type de média
- Les tokens et la grille sont superposés normalement

### Remarques

- La détection du type de média est gérée côté serveur (`server/media-types.ts`)
- Les vidéos YouTube sont intégrées via l'API YouTube Player avec paramètres de lecture automatique en boucle
- Pour les vidéos / GIFs, la synchronisation MJ/joueurs se fait via le partage du temps de lecture et du type de média
