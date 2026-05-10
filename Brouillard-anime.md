## Brouillard de guerre animé

Navis intègre un brouillard de guerre animé utilisant un shader GLSL personnalisé avec **FBM (Fractal Brownian Motion)** et **domain warping** pour un effet organique et dynamique.

### Fonctionnement

- Le brouillard n'est pas statique — il ondule et se déforme en continu, créant une ambiance naturelle et immersive
- L'effet est visible à la fois par le MJ et par les joueurs en temps réel
- Le rendu est réalisé côté client via Three.js/react-three-fiber avec des shaders GLSL

### Particularités

- L'animation est continue et synchronisée entre le MJ et les joueurs
- L'effet visuel utilise du bruit de Perlin procédural (FBM) combiné à du domain warping pour des motifs organiques non répétitifs
- Fonctionne avec tous les types de maps (images, GIF, vidéos, YouTube)

### Notes techniques

- Le brouillard est rendu via un shader personnalisé dans `server/map-lib.ts` et les composants React associés
- La révélation et le masquage des zones fonctionnent de la même manière que le brouillard standard — le rendu animé s'applique automatiquement
