**Navis** est une application web de table virtuelle (VTT) pour les jeux de rôle sur table (JDR). Forkée de [dungeon-revealer](https://github.com/dungeon-revealer/dungeon-revealer) et adaptée pour une campagne D&D personnelle, elle permet au Maître du Jeu (MJ) de partager une carte de jeu avec les joueurs et de révéler progressivement des zones via un système de brouillard de guerre (*fog of war*).

## Ce que voit le MJ

L'interface MJ (`/mj`) donne un accès complet à la carte, aux tokens, à la météo, aux notes et aux outils de révélation.

## Ce que voient les joueurs

Les joueurs (`/`) voient la carte partagée en temps réel avec les zones révélées, les tokens visibles, la météo et le tchat.

## Fonctionnalités principales

- **Brouillard de guerre animé** — shader GLSL personnalisé avec FBM (*Fractal Brownian Motion*) et *domain warping* pour un effet organique et animé
- **Système météo** — pluie, tempête, neige et soleil avec intensité et direction du vent ajustables, synchronisé en direct via GraphQL
- **Maps animées** — support des GIF, vidéos (MP4/WebM/OGG) et URLs YouTube comme fond de carte
- **Interface française** — UI entièrement traduite en français
- **Tokens** — formes colorées/icônes pour créatures, PJs, objets
- **Grille configurable** — grille superposée pour l'alignement et la révélation par zones
- **Notes** — système de notes en Markdown avec éditeur Monaco, recherche plein texte, permissions (MJ seul / public)
- **Tchat** — tchat en temps réel avec lancer de dés intégré (`[1d20]`, `[3d6]`, etc.)
- **Macros de dés** — macros simples, templates et templates avancés basés sur Liquid
- **Authentification** — protection optionnelle par mot de passe (MJ et/ou joueurs)
- **Multi-plateforme** — fonctionne sur ordinateur, tablette et mobile
