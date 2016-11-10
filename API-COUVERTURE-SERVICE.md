# API COUVERTURE SERVICE
## Contexte
L'api serveur de couverture permet d'afficher la première et la quatrième page de couverture des documents édités ou diffusés en France, et reçus par la BnF au titre du Dépôt Légal.

## Documentation
L'API couverture service est une API "URL" en mode GET qui donne l'image (de la première ou de la quatrième de couverture) du document au format jpeg ou png.

**URL** : http://catalogue.bnf.fr/couverture

**Paramètres**

| Paramètre  | Obligatoire | Format |Valeur | Libellé  |
| ---------  | ------------| ------ | ------| -------- |
| appName    | Oui | String | NE | L'application appelante. La valeur à utiliser est "NE" |
| idArk      | Oui | String | - | L' identifiant ARK du document (requis si idImage non utilisé) |
| couverture | Oui | Numérique | 1 ou 4 |1 pour la première de couverture , 4 pour la quatrième de couverture |
| largeur    | Non |  Numérique | La largeur de l'image |
| hauteur    | Non |  Numérique | - | La hauteur de l'image |
| idImage    | Oui |  Numérique | - | L'identifiant de l'image du document (requis si idArk non utilisé)|

