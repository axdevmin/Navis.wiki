L'application est séparée en deux sections : une pour le Maître du Jeu (MJ) et une pour les joueurs.

## Maître du Jeu

Le MJ et les joueurs doivent être sur le même réseau local (généralement un réseau Wi-Fi). Le MJ démarre le serveur (voir [Installation](Installation)), navigue vers `your-ip:3000/mj` dans un navigateur, puis entre un mot de passe s'il est configuré. Il uploadera une image de carte, la partagera avec les joueurs et utilisera les outils pour révéler les zones.

Les joueurs naviguent vers `your-ip:3000` sur leurs propres appareils (ordinateur, tablette, téléphone). Les informations de connexion sont affichées dans le terminal pour commodité.

Pour effacer des zones de la carte, cliquez et dessinez sur la carte. Vous pouvez basculer entre les modes Révéler et Cacher. Vous pouvez aussi utiliser l'outil Zone pour révéler ou masquer des sections. Quand le MJ est prêt à partager avec les joueurs, il clique sur "Envoyer".

Le bouton "Marquer" affiche un cercle pendant un certain temps pour indiquer un point d'intérêt.

Pour changer de carte, cliquez sur "Médiathèque", sélectionnez une carte déjà uploadée et cliquez sur "Charger". L'indicateur "LIVE" en bas à droite indique si la carte affichée par le MJ est partagée avec les joueurs. Le bouton "Arrêter le partage" vide l'écran des joueurs pour préparer une nouvelle carte.

Vous pouvez ajouter un [jeton](Jetons) avec l'outil Jeton. Cliquez n'importe où sur la carte pour le placer. Faites un clic droit sur un jeton pour ouvrir le menu contextuel : vous pouvez modifier son label, sa couleur, sa taille, le verrouiller, le rendre visible par les joueurs, ou lier une note.

### Raccourcis

| Touche | Fonction |
|--------|----------|
| `1` | Outil déplacement |
| `2` | Outil zone |
| `3` | Outil pinceau |
| `4` | Outil marquer |
| `5` | Outil jeton |
| `Maj` | Basculer cacher/révéler |
| `CMD/Ctrl + S` | Envoyer la carte aux joueurs |
| `Alt` (maintenir) | utiliser l'outil déplacement temporairement, retour au mode précédent après relâchement |

## Joueurs

Naviguez vers le serveur avec un navigateur web et attendez sur la page d'accueil. (Les informations de connexion sont affichées dans le terminal.) Quand le MJ est prêt, il enverra la carte sur votre page. Vous verrez l'image partagée (zones révélées uniquement). Vous pouvez zoomer/dézoomer et vous déplacer sur la carte. En cliquant longuement, vous placez un point d'intérêt (cercle rouge).

### Interface simplifiée

Ajoutez `?map_only` à l'URL pour masquer le tchat et les notes. Exemple : `http://localhost:3000/?map_only`. Utile si tous les joueurs sont autour d'une table avec un seul écran.

Peut être combiné avec le mot de passe : `http://localhost:3000/?map_only&password=foobar123`.

## Fonctionnalités spécifiques à Navis

- **Brouillard animé** — le brouillard de guerre utilise un shader GLSL avec FBM + domain warping pour un effet organique animé, visible dans la vue MJ et joueur
- **Météo** — activez la météo depuis les contrôles MJ : pluie, tempête, neige ou soleil, avec réglage de l'intensité et de l'angle du vent. Synchronisée en direct avec les joueurs
- **Maps YouTube** — utilisez une URL YouTube comme carte (lecture en boucle, sans son, sans contrôles visibles)
- **Maps animées** — importez des GIF ou des vidéos (MP4/WebM/OGG) — Navis détecte automatiquement le type de média
