Les notes sont des documents que l'utilisateur peut créer dans Navis. Cliquez sur le bouton `Notes` en bas pour voir la bibliothèque de notes. Vous pouvez voir les notes existantes ou en créer de nouvelles.

## Créer des notes

Cliquez sur `Créer une note` dans la bibliothèque pour créer une nouvelle note.

Les notes sont écrites en syntaxe [Markdown](https://guides.github.com/features/mastering-markdown/). Des boutons permettent d'insérer la syntaxe pour les tâches courantes : **gras**, _italique_, listes, images et liens. Vous pouvez définir les permissions de la note : privée (visible uniquement par le MJ) ou publique (visible par tout le monde).

Les notes peuvent être utilisées de nombreuses façons : statistiques de créatures/PJ, descriptions de salle, règles système, etc.

### CSS personnalisé dans les notes

Il est possible de déclarer et d'utiliser des styles CSS dans les notes, via la balise HTML `style` :

```html
<style>
  .red {
    color: red;
  }
</style>

Mon contenu Markdown. Il peut être <span class="red">rouge</span>.
```

Les styles CSS sont limités à la note dans laquelle ils sont déclarés. Seul un sous-ensemble de règles CSS est autorisé :

`display`, `background-color`, `padding`, `padding-left`, `padding-right`, `padding-top`, `padding-bottom`, `margin`, `margin-left`, `margin-right`, `margin-bottom`, `margin-top`, `height`, `width`, `max-width`, `min-width`, `max-height`, `min-height`, `border`, `border-left`, `border-right`, `border-top`, `border-bottom`, `color`, `font-size`, `font-family`, `text-align`, `line-height`, `font-style`, `font-weight`, `text-transform`, `text-decoration`, `text-shadow`, `flex`, `flex-basis`, `flex-direction`, `flex-flow`, `flex-grow`, `flex-shrink`, `flex-wrap`, `order`, `justify-content`, `align-items`, `align-self`, `align-content`

## Rechercher des notes

Sur la page principale, cliquez sur l'icône de recherche en haut à droite. Une boîte de recherche apparaît. Les joueurs peuvent aussi rechercher dans les notes publiques.

## Importer des notes

En tant que MJ, il est possible d'importer des fichiers Markdown dans Navis. Glissez-déposez une archive `.zip` contenant des fichiers Markdown ou un fichier Markdown seul dans la section MJ pour démarrer l'import.

Les fichiers doivent suivre ce format :

```md
---
id: identifiant-unique
title: Le titre de la note
is_entry_point: true
---

Ceci est le texte de la note. Il peut contenir du Markdown : **gras**, [liens](http://example.com).
```

Les fichiers **DOIVENT** commencer par un en-tête délimité par `---` :

- **`id`** — identifiant unique global. Pour les imports volumineux, préfixez avec quelque chose comme `collection-1-` pour éviter les conflits.
- **`title`** — le titre de la note.
- **`is_entry_point`** — `true` ou `false` selon si la note doit apparaître dans la bibliothèque comme point d'entrée.
