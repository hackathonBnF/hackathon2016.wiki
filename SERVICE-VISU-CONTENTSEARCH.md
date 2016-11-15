#Service de recherche dans le texte
##Contexte

J'ai un document pour lequel la recherche plein texte est possible (ie, nqamoyen > 060.00, cf exemple dans [service OAIRecord](https://github.com/hackathonBnF/hackathon2016/wiki/SERVICE-VISU-OAIRECORD)
Ce service renvoie une liste d’occurrences d’un mot donné au sein d’un document.


* Verbe ContentSearch : http://gallica.bnf.fr/services/ContentSearch
Paramètres:
* ark: Il est obligatoire. Identifiant ARK du document numérique, de la forme bpt6kxxxxx ou btv1bxxxxx.
* query: Il est obligatoire. Il s'agit des termes de la recherche à trouver dans ce document
* page: Il est optionnel. Il s'agit du numéro de page sur laquelle effectuer la recherche. Il s'agit du numéro de la balise <ordre> du verbe [Pagination](https://github.com/hackathonBnF/hackathon2016/wiki/SERVICE-VISU-PAGINATION).
* startResult : Il est optionnel. il est utliser pour paginer l'intégralité des résultat sachant que nous bloquons à 10 le nombre d'éléments retourné par le service.


* Exemple :
 http://gallica.bnf.fr/services/ContentSearch?ark=bpt6k5460422k&query=hugo

       <?xml version="1.0" encoding="UTF-8" ?> 
       <results countResults="4" searchTime="0:00:00.090">
       <items>
       <item score="11.103291">
       <alto_id>alto.5460422</alto_id> 
       <ark>bpt6k5460422k</ark> 
       <altoid countResults="1">
       <altoidstring height="46" hpos="792" vpos="1664" width="100">PAG_00000010_ST000131</altoidstring> 
       </altoid>
       <indexation_date>Wed Feb 08 11:18:36 CET 2012</indexation_date> 
       <p_id>PAG_00000010</p_id> 
       <p_height>2150</p_height> 
       <p_width>1270</p_width> 
       <events>1</events> 
       <content>encore de. sa main l'allier du comte de Salin, qui estoit capitaine d'une compaignie d'Allemans ; et tua aussi don <span class="highlight">Hugo</span> de Car-</content> 
       </item>
       <item score="11.103291">
       <alto_id>alto.5460422</alto_id> 
       <ark>bpt6k5460422k</ark> 
       <altoid countResults="1">
       <altoidstring height="47" hpos="514" vpos="915" width="101">PAG_00000173_ST000061</altoidstring> 
       </altoid>
       <indexation_date>Wed Feb 08 11:18:38 CET 2012</indexation_date> 
       <p_id>PAG_00000173</p_id> 
       <p_height>2138</p_height> 
       <p_width>1153</p_width> 
       <events>1</events> 
       <content>1870) ; quelque chose comme si on envoyait à <span class="highlight">Hugo</span> une petite grammaire de Lhomond : « la grammaire est l'art d'écrire et de parler correctement; pour écrire, on se sert de mots, etc. » Il faut lire -r- je- ne parle toujours que des pièces authentiques — une dépêche de Me Gambetta à laquelle il fait</content> 
       </item>
       <item score="11.103291">
       <alto_id>alto.5460422</alto_id> 
       <ark>bpt6k5460422k</ark> 
       <altoid countResults="1">
       <altoidstring height="47" hpos="426" vpos="1421" width="101">PAG_00000355_ST000104</altoidstring> 
       </altoid>
       <indexation_date>Wed Feb 08 11:18:39 CET 2012</indexation_date> 
       <p_id>PAG_00000355</p_id> 
       <p_height>2132</p_height> 
       <p_width>1186</p_width> 
       <events>1</events> 
       <content>et de la vanité; c'est le courage, c'est le dévouement, c'est l'amour du travail et la religion du devoir; c'est la pureté des coeurs, c'est la sincérité du langage, c'est l'amour de la famille et l'amour de la patrie, la grande famille. » Et rappelons le jugement éloquent, porté par Victor <span class="highlight">Hugo</span> en 1848</content> 
       </item>
       <item score="11.103291">
       <alto_id>alto.5460422</alto_id> 
       <ark>bpt6k5460422k</ark> 
       <altoid countResults="1">
       <altoidstring height="37" hpos="864" vpos="1575" width="108">PAG_00000357_ST000117</altoidstring> 
       </altoid>
       <indexation_date>Wed Feb 08 11:18:39 CET 2012</indexation_date> 
       <p_id>PAG_00000357</p_id> 
       <p_height>2132</p_height> 
       <p_width>1214</p_width> 
       <events>1</events> 
       <content>l'une et empêcher l'autre. » e V. <span class="highlight">HUGO</span>. » Ce pauvre grand poëte, par quelle aber-</content> 
       </item>
       </items>
       </results>


Ici 4 pages on répondu pour le documents

## Les éléments du flux xml

La réponse est contenue dans la balise <results>. L'attribut countResults permet de connaître le nombre de pages ayants au moins une occurrence.

Chaque occurrence trouvée est placée dans une balise <item>, elles mêmes contenues dans une balise <items>. 

L'attribut score est le score donné par le moteur de recherche, et n'est pas exploité dans l'interface.

* <alto_id>: Identifiant ALTO (~ fichier XML contenant l'OCR et les positions des mots). 

* <altoid> contient des informations détaillées de chaque mot trouvé sur l'image. L'attribut countResults renseigne sur le nombre de mots trouvés:

* <altoidstring>: Il s'agit d'un rectangle représentant le mot. Les attributs:
**<height>: détermine la hauteur du rectangle en pixels.
**<width>:   détermine la largeur du rectangle en pixels.
**<hpos>:    détermine la position X du rectangle sur la page en pixels
**<vpos>:   détermine la position Y du rectangle sur la page en pixels.
Ces informations ont été générées par le logiciel de reconnaissance de caractères, et se basent sur la taille physique du fichier master numérisé:

* <p_height>: Hauteur en pixels du fichier master

* <p_width>:   Largeur en pixels du fichier master.

On renvoie systématiquement une version réduite de l’image (png ou jpeg) par rapport au master original (généralement tif), les valeurs de positions affichées doivent donc être calculées par rapport à des coordonnées correspondant aux dimensions du fichier original.

* <indexation_date>: Date d'indexation du fichier ALTO.

* <events>: Information redondante avec l'attribut countResults de la balise <altoid>.

* <content>: Flux HTML contenant un extrait pour cette page avec un taggage de la partie qui correspond à la recherche (contenu de la balise <span class="highlight">) . Le visualiseur image/mosaïque pour les documents de type image, cartes, manuscrits exploite cette donnée pour afficher la légende surlignée.



##Difficulté
Parsinf classique d'une flux xml, pas de difficultés