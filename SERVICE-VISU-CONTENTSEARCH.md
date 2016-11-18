# Service de recherche dans le texte
## Contexte

J'ai un document pour lequel la recherche plein texte est possible (ie, nqamoyen > 060.00, cf exemple dans [[service OAIRecord|SERVICE-VISU-OAIRECORD]])

Ce service renvoie une liste d’occurrences d’un mot donné au sein d’un document.


* Verbe `ContentSearch` : http://gallica.bnf.fr/services/ContentSearch

Paramètres:
* `ark` : (paramètre obligatoire) identifiant ARK du document numérique, de la forme bpt6kxxxxx ou btv1bxxxxx.
* `query` : (paramètre obligatoire) termes de la recherche à trouver dans ce document
* `page` : (paramètre optionnel) numéro d'ordre de page sur laquelle effectuer la recherche. Il s'agit du numéro de la balise `<ordre>` du verbe [[Pagination|SERVICE-VISU-PAGINATION]].
* `startResult` : (paramètre optionnel) il est utiliser pour paginer l'intégralité des résultat sachant que nous bloquons à 10 le nombre d'éléments retourné par le service.


* Exemple :

 `http://gallica.bnf.fr/services/ContentSearch?ark=bpt6k5460422k&query=hugo`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<results ResultsGenerationSearchTime="0:00:00.050" countResults="4" searchTime="50">
	<query>hugo</query>
	<items>
		<item>
			<altoid/>
			<p_id>PAG_357</p_id>
			<p_width/>
			<p_height/>
			<content>e V. &lt;span class='highlight'&gt;HUGO&lt;/span&gt;</content>
			<events/>
		</item>
		<item>
			<altoid/>
			<p_id>PAG_173</p_id>
			<p_width/>
			<p_height/>
			<content>quelque chose comme si on envoyait à &lt;span class='highlight'&gt;Hugo&lt;/span&gt; une petite grammaire de Lhomond : « la grammaire est l'art d'écrire et de parler correctement</content>
			<events/>
		</item>
		<item>
			<altoid/>
			<p_id>PAG_355</p_id>
			<p_width/>
			<p_height/>
			<content>Et rappelons le jugement éloquent, porté par Victor &lt;span class='highlight'&gt;Hugo&lt;/span&gt; en 1848 : ee Deux républiques sont possibles</content>
			<events/>
		</item>
		<item>
			<altoid/>
			<p_id>PAG_10</p_id>
			<p_width/>
			<p_height/>
			<content>et tua aussi don &lt;span class='highlight'&gt;Hugo&lt;/span&gt; de Car</content>
			<events/>
		</item>
	</items>
</results>
```

Ici 4 pages ont répondu pour le document

## Les éléments du flux xml

La réponse est contenue dans la balise `<results>`. L'attribut `countResults` permet de connaître le nombre de pages ayant au moins une occurrence.

Chaque occurrence trouvée est placée dans une balise `<item>`, elles mêmes contenues dans une balise `<items>`. 

L'attribut `score` est le score donné par le moteur de recherche, et n'est pas exploité dans l'interface.

* `<alto_id>` : identifiant ALTO (~ fichier XML contenant l'OCR et les positions des mots). 

* `<altoid>` contient des informations détaillées de chaque mot trouvé sur l'image. L'attribut `countResults` renseigne sur le nombre de mots trouvés :

* `<altoidstring>` : il s'agit d'un rectangle représentant le mot. Les attributs:
 * `<height>` : détermine la hauteur du rectangle en pixels.
 * `<width>` :   détermine la largeur du rectangle en pixels.
 * `<hpos>` :    détermine la position X du rectangle sur la page en pixels
 * `<vpos>` :   détermine la position Y du rectangle sur la page en pixels.
Ces informations ont été générées par le logiciel de reconnaissance de caractères, et se basent sur la taille physique du fichier master numérisé:

* `<p_height>` : hauteur en pixels du fichier master

* `<p_width>` :   largeur en pixels du fichier master.

On renvoie systématiquement une version réduite de l’image (png ou jpeg) par rapport au master original (généralement tif), les valeurs de positions affichées doivent donc être calculées par rapport à des coordonnées correspondant aux dimensions du fichier original.

* `<indexation_date>` : date d'indexation du fichier ALTO.

* `<events>` : information redondante avec l'attribut `countResults` de la balise `<altoid>`.

* `<content>` : flux HTML contenant un extrait pour cette page avec un taggage de la partie qui correspond à la recherche (contenu de la balise `<span class="highlight">`). Le visualiseur image/mosaïque pour les documents de type image, cartes, manuscrits exploite cette donnée pour afficher la légende surlignée.

## Difficulté

Parsing classique d'un flux xml, pas de difficultés