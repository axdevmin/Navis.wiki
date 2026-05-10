## Macros de message de tchat

### Macro simple

```hbs
<ChatMacro message="Attaque à la hache [1d20] inflige [2d6] Dégâts">
  Attaque à la hache
</ChatMacro>
```

Vous pouvez intégrer des lancers de dés en utilisant une formule de dés entourée de crochets. Vous pouvez aussi simplement taper les lancers directement dans le tchat.

Exemples de lancers :

- `[1d20]`
- `[3d6]`
- `[(1d4 + 1) * 3 ]`
- `[1d9000]`

En passant du mode édition au mode rendu, la macro ci-dessus sera affichée comme un bouton cliquable avec le texte `Attaque à la hache`. Cliquez pour envoyer le message au tchat !

### Template macro

Pour des templates plus complexes, il est recommandé d'utiliser un template :

```hbs
<Template id="attackTemplate">
  <Box>
    <BoxRow>
      <span style="color:red;font-weight:bold">Attaque avec {{weapon}}</span>
    </BoxRow>
    <BoxRow>
      <BoxColumn>
        Jet d'attaque
      </BoxColumn>
      <BoxColumn>
        {{attackRollFormula}}
      </BoxColumn>
    </BoxRow>
    <BoxRow>
      <BoxColumn>
        Dégâts
      </BoxColumn>
      <BoxColumn>
        {{damageRollFormula}}
      </BoxColumn>
    </BoxRow>
  </Box>
</Template>

<ChatMacro
  templateId="attackTemplate"
  var-weapon="Hachette"
  var-attackRollFormula="[1d20 + 5]"
  var-damageRollFormula="[1d6 + 6]"
>
  Attaque à la hachette
</ChatMacro>

<ChatMacro
  templateId="attackTemplate"
  var-weapon="Hache"
  var-attackRollFormula="[1d20 + 4]"
  var-damageRollFormula="[1d4 + 4]"
>
  Attaque à la dague
</ChatMacro>
```

Un template se déclare avec la balise `Template` et un `id` unique. À l'intérieur du template, vous pouvez utiliser :

- `div` (attribut autorisé : `style`)
- `span` (attribut autorisé : `style`)

Ainsi que les composants personnalisés suivants :

- `Box` — boîte avec bordure grise et coins arrondis
- `BoxRow` — ligne horizontale
- `BoxColumn` — colonne horizontale

Les variables sont délimitées par `{{maVariable}}`. Les valeurs sont passées via `var-` sur le `ChatMacro`.

### Templates avancés (Liquid)

Pour des calculs complexes et des lancers conditionnels, utilisez l'API basée sur [Liquid](https://shopify.github.io/liquid/).

Cela permet des fonctionnalités puissantes comme les conditionnels, les déclarations de variables et les opérations mathématiques.

#### Exemple

```hx
<Template
  id="attackTemplate"
  var-score={{
    "type": "number",
    "label": "Score de Caractéristique",
    "value": 17
  }}
  var-handicap={{
    "type": "number",
    "label": "Handicap",
    "value": 0,
    "min": -20,
    "max": 20
  }}
>
  {% assign attackRoll = "1d20" | diceRoll %}
  {% assign result = attackRoll.result | plus: vars.handicap %}
  <div style="color:red;font-weight:bold">Attaque avec {{weapon}}</div>
  <div>
    <span style="font-weight:bold">Jet d'attaque :</span>
    {% renderDiceRoll attackRoll %}
  </div>
  {% if attackRoll.result == 1 or attackRoll.result == 20 %}
    {% assign criticalHitRoll = "1d20" | diceRoll %}
    {% assign criticalResult = criticalHitRoll.result | plus: vars.handicap %}
    <div>
      <span style="font-weight:bold">Confirmation :</span>
      {% renderDiceRoll criticalHitRoll %}
    </div>
  {% endif %}
  {% if vars.handicap != 0 %}
   <div><span style="font-weight:bold">Handicap :</span> {{vars.handicap}}</div>
  {% endif %}
  <div>
  {% if criticalResult.result == 1 or criticalResult <= vars.score and attackRoll.result == 1 %}
    COUP CRITIQUE !
  {% elsif criticalResult.result == 20 or criticalResult > vars.score and attackRoll.result == 20 %}
    ÉCHEC CRITIQUE !
  {% elsif result <= vars.score %}
    Réussi !
  {% else %}
    Raté !
  {% endif %}
</Template>
```

#### Lancer de dés dans les templates

Utilisez le filtre `diceRoll` : `{% assign attackRoll = "1d20" | diceRoll %}`

Utilisez `renderDiceRoll` pour afficher un lancer : `{% renderDiceRoll attackRoll %}`

Le résultat est accessible via `attackRoll.result`.

#### Variables globales

```json5
{
 "context": {
   "authorName": "Hans"
 },
 "vars": {
   "value1": string | number | array | object,
   "value2": string | number | array | object,
 }
}
```

`{{context.authorName}}` donne le nom de l'auteur.

#### Types de variables modifiables

- **`text`** — champ texte
- **`number`** — champ nombre avec min, max, step
- **`select`** — menu déroulant avec options
