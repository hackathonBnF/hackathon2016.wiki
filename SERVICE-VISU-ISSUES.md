#Service de Recherche Périodique
## Contexte
Ce service permet de récupérer les années de parution d’un périodique transmis en paramètre.
* Verbe Issues : http://gallica.bnf.fr/services/Issues

Ce service permet de récupérer les années de parution d’un périodique transmis en paramètre.

Paramètres:
* ark: Identifiant ARK du périodique, de la forme « cb34355551z/date ».
* date : Date pour laquelle on souhaite récupérer les fascicules.

Renvoie:
*Sans paramètre date, le service renvoie la liste complète des années où il existe au moins un fascicule consultable, triée par année.
*Avec paramètre date, le service renvoie tous les fascicules consultables, triés par jour de parution.


Exemple 1 :

Récupération de toutes les dates de parution pour le périodique ‘le figaro’ (ark : cb34355551z/date) : [http://gallica.bnf.fr/services/Issues?ark=cb34355551z/date](http://gallica.bnf.fr/services/Issues?ark=cb34355551z/date)

    <?xml version="1.0" encoding="UTF-8"?>
    <issues compile_time="0:00:00.267" list_type="years" parent_ark="cb34355551z/date" total_issues="332" uc3="yes">
    <year num_issues="2">1826</year>
    <year num_issues="2">1827</year>
    <year num_issues="5">1828</year>
    <year num_issues="4">1829</year>
    <year num_issues="3">1830</year>
    <year num_issues="1">1831</year>
    <year num_issues="5">1832</year>
    <year num_issues="1">1834</year>
    </issues>

Parmi les attributs de la balise issues :
* total_issues : Nombre total de fascicules de ce titre de périodique.
* UC3 : Signale si ce périodique est de type UC3 ou NUM : si un calendrier peut être construit. Valeur possible : yes / no. La grande majorité des périodiques sont de type UC3. 
* balise year : contient une année d'édition. Parmi les attributs des balises year :num_issues : Nombre de fascicules de l’année.

La liste est triée par ordre croissant sur les années de parution.


Exemple 2 :

Récupération des identifiants ark des documents numériques de tous les fascicules parus pour le périodique ‘le figaro’ (ark : cb34355551z/date) à une date donnée (1828) : [http://gallica.bnf.fr/services/Issues?ark=cb34355551z/date&date=1828](http://gallica.bnf.fr/services/Issues?ark=cb34355551z/date&date=1828)

    <?xml version="1.0" encoding="UTF-8"?>
    <issues compile_time="0:00:00.010" date="1828" list_type="issue" parent_ark="cb34355551z/date">
    <issue ark="bpt6k2657796" dayOfYear="19">1828/01/19 (Numéro 10). Note : erreur de numérotation.</issue>
    <issue ark="bpt6k2658661" dayOfYear="108">1828/04/17 (Numéro 108).</issue>
    <issue ark="bpt6k265883k" dayOfYear="125">1828/05/04 (Numéro 125).</issue>
    <issue ark="bpt6k2659950" dayOfYear="238">1828/08/25 (Numéro 237).</issue>
    <issue ark="bpt6k266116d" dayOfYear="360">1828/12/25 (Numéro 360-361)-1828/12/26. Note : un seul fascicule pour jeudi       et vendredi.</issue>
    </issues>

La liste est triée par ordre croissant sur les jours de parution des fascicules

Chaque fascicule de périodique est identifié par une balise issue. Parmi les attributs :
* ark : Identifiant ARK du fascicule.
* dayOfYear : Date de parution du fascicule, il s’agit du jour de l’année de parution.

Le contenu texte de la balise est ce que l’on appelle la ‘précision’ du fascicule. Il s’agit de contenu texte contenant en général le jour de parution (sous la forme année/mois/jour), mais peut contenir d’autres informations textuelles complémentaires. Il ne faut pas se baser sur le texte pour en déduire année/mois/jour, on peut avoir n’importe quoi (juste le char ‘.’ par ex).

##Difficulté
Parsinf classique d'une flux xml, pas de difficultés