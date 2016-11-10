# API COUVERTURE SERVICE
## Contexte
L'api couverture service permet d'afficher la première et la quatrième page de couverture des documents édités ou diffusés en France, et reçus par la BnF au titre du Dépôt Légal.

## Documentation
L'API couverture service est une API "URL" en mode GET qui donne l'image (de la première ou de la quatrième de couverture) du document au format jpeg ou png.

**URL :** http://catalogue.bnf.fr/couverture

**Paramètres de l'url :**

| Paramètre  | Obligatoire | Format |Valeur | Libellé  |
| ---------  | ------------| ------ | ------| -------- |
| appName    | Oui | String | NE | L'application appelante. La valeur à utiliser est "NE" |
| idArk      | Oui | String | - | L' identifiant ARK du document (requis si idImage non utilisé) |
| couverture | Oui | Numérique | 1 ou 4 |1 pour la première de couverture , 4 pour la quatrième de couverture |
| largeur    | Non |  Numérique | - | La largeur de l'image |
| hauteur    | Non |  Numérique | - | La hauteur de l'image |
| idImage    | Oui |  Numérique | - | L'identifiant de l'image du document (requis si idArk non utilisé)|

**Exemple :**

Récupération de la première page de couverture avec idArk:<BR>
http://catalogue.bnf.fr/couverture?&appName=NE&idArk=ark:/12148/cb450989938&couverture=1


Récupération de la quatrième page de couverture avecidArk:<BR>
http://catalogue.bnf.fr/couverture?&appName=NE&idArk=ark:/12148/cb450989938&couverture=4


Récupération de la première page de couverture en mode vignette avec idArk:<BR>
http://catalogue.bnf.fr/couverture?&appName=NE&idArk=ark:/12148/cb450989938&couverture=1&largeur=100&hauteur=250



Récupération de la première page de couverture avec idImage:<BR>
http://catalogue.bnf.fr/couverture?&appName=NE&idImage=210832&couverture=1



Récupération de la quatrième page de couverture avec idImage:<BR>
http://catalogue.bnf.fr/couverture?&appName=NE&idImage=210833&couverture=4



Récupération de la première page de couverture en mode vignette avec idImage:<BR>
http://catalogue.bnf.fr/couverture?&appName=NE&idImage=210832&couverture=1&largeur=100&hauteur=250



## Difficultés
L' API est une API "URL" en mode GET. Cette API est très simple à utiliser. 
La difficulté est d'identifier les documents qui ont une première et de quatrième page de couverture.

**Comment identifier les documents avec première page et quatrième page de couverture ?**
* L'identification est visuelle depuis la bibliographie nationale (http://bibliographienationale.bnf.fr/).

    Par exemple en feuilletant le numéro 20/2016 (24 oct 2016) sur le cadre de classement 004 informatique (http://bibliographienationale.bnf.fr/Livres/M20_16.h/cadre004-1.html), une liste de titres s'affiche avec des vignettes de première page de couverture. Un livre blanc représente une absence de page de couverture.


    Cliquer sur FRBNF45098993 du titre "Joomal! 3 le livre pour tous V.6". Ce lien pointe sur http://catalogue.bnf.fr/ark:/12148/cb450989938.  Ici ark:/12148/cb450989938 représente l'idArk.


    La bibliographie nationale a appelé l'API couverture service avec l'url suivante :<BR>
http://catalogue.bnf.fr/couverture?&appName=NE&idArk=ark:/12148/cb450989938&couverture=1 :+1:
<BR><BR>

* L'identification depuis le catalogue (http://catalogue.bnf.fr/) est réalisée sur la présence de la zone 950 de la notice au format Intermarc.

    Par exemple, depuis le catalogue (http://catalogue.bnf.fr/), faire une recherche : "joomla".

    Une liste de résultat de notices s'affiche. Des vignettes s'affichent si la zone 950 est présente dans la notice.

    Cliquer sur la vignette bleue correspondant au titre "Joomla! 3, le livre pour tous V.6".

    Afficher le format Intermarc :
<pre>950 .. $a 210832 $b C1
950 .. $a 210833 $b C4 </pre> 
    En fin de notice, 2 zones "950" sont présentes. Une pour la première page de couverture , une pour la quatrième   page de couverture. Le §a représente l'idImage, le $b le numéro de la page de couverture sans le "C".

    Le catalogue a appelé l'API couverture service avec les 2 urls suivantes:<BR>
    http://catalogue.bnf.fr/couverture?&appName=NE&idImage=210832&couverture=1 :+1:<BR>
    http://catalogue.bnf.fr/couverture?&appName=NE&idImage=210833&couverture=4 :+1:<BR>

## Client de l'API :
http://bibliographienationale.bnf.fr/ (utilisation avec idArk).<BR>
http://catalogue.bnf.fr/ (utilisation avec idImage).