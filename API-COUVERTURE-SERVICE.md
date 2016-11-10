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

**Exemple :**

Récupération de la première page de couverture avec idArk:<BR>
<pre>http://catalogue.bnf.fr/couverture?&appName=NE&idArk=ark:/12148/cb450989938&couverture=1</pre> 

Récupération de la quatrième page de couverture avecidArk
<pre> http://catalogue.bnf.fr/couverture?&appName=NE&idArk=ark:/12148/cb450989938&couverture=4 </pre>


Récupération de la première page de couverture en mode vignette avec idArk
<pre> http://catalogue.bnf.fr/couverture?&appName=NE&idArk=ark:/12148/cb450989938&couverture=1&largeur=100&hauteur=250 </pre>



Récupération de la première page de couverture avec idImage:
<pre>http://catalogue.bnf.fr/couverture?&appName=NE&idImage=210832&couverture=1 </pre>


Récupération de la quatrième page de couverture avec idImage
<pre>http://catalogue.bnf.fr/couverture?&appName=NE&idImage=210833&couverture=4 </pre>


Récupération de la première page de couverture en mode vignette avec idImage
<pre>http://catalogue.bnf.fr/couverture?&appName=NE&idImage=210832&couverture=1&largeur=100&hauteur=250 </pre>

## Difficultés
L' API est une API "URL" en mode GET. Cette API est très simple à utiliser. 
La difficulté est d'identifié  les documents qui ont une première et de quatrième page de couverture.

**Comment identifiés les documents avec première page et quatrième page de couverture ?**
* L'identification est visuelle depuis la bibliographie nationale ( http://bibliographienationale.bnf.fr/)
Par exemple nn feuilletant le numéro 20/2016 (24 oct 2016) sur le cadre de classement 004 informatique ( http://bibliographienationale.bnf.fr/Livres/M20_16.h/cadre004-1.html), les vignettes de première page de couverture s'affichent. Un Livre blanc représente une absence de page de couverture.<BR>
Sur le livre "Joomal!5 le livre pour tous V.6 " , cliquer sur FRBNF45098993. Ce lien pointe sur le catalogue http://catalogue.bnf.fr/ark:/12148/cb450989938.  Ici ark:/12148/cb450989938 représente l'idArk. <BR>

La bibliographie nationale a appelé l'API couverture service avec l'url suivante :<BR>
<pre>http://catalogue.bnf.fr/couverture?&appName=NE&idArk=ark:/12148/cb450989938&couverture=1 </pre>


* L'identification depuis le catalogue (http://catalogue.bnf.fr/) est réalisée sur la présence de la zone 950 de la notice au format Intermac:<BR>
Par exemple, depuis le catalogue (http://catalogue.bnf.fr/), faire une recherche : joomla.<BR>

Une liste de résultat de notice est affichée avec des vignettes si la zone 950 est présente dans la notice.
Cliquer sur la vignette bleue ( correspondant au titres "Joomla!3, le livre pour touts V.6")<BR>
Afficher le format Intermarc : <BR>
<pre>950 .. $a 210832 $b C1
950 .. $a 210833 $b C4 </pre> <BR>
En fin de notices, 2 zones 950 sont présentent. Une pour la première page de couverture , une pour la quatrième   page de couverture. Le §a représente l'idImage, le $b le numéro de la page de couverture dans le "C".<BR>

Le catalogue a appelé l'API couverture service avec les 2 urls suivantes: 
<pre>http://catalogue.bnf.fr/couverture?&appName=NE&idImage=210832&couverture=1
http://catalogue.bnf.fr/couverture?&appName=NE&idImage=210833&couverture=4 </pre>

## Client de l'API:
http://bibliographienationale.bnf.fr/ (utilisation avec idArk) <BR>
http://catalogue.bnf.fr/ ( utilisation avec idImage)