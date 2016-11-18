#Service de Recherche Périodique
## Contexte

Ce service permet de récupérer les années de parution d’un périodique transmis en paramètre.
* Verbe `Issues` : http://gallica.bnf.fr/services/Issues

Ce service permet de récupérer les années de parution d’un périodique transmis en paramètre.

Paramètres :
* ark : identifiant ARK du périodique, de la forme « cb34355551z/date ».
* date : date pour laquelle on souhaite récupérer les fascicules.

Renvoie :
* sans paramètre `date`, le service renvoie la liste complète des années où il existe au moins un fascicule consultable, triée par année.
* avec paramètre `date`, le service renvoie tous les fascicules consultables, triés par jour de parution.


**Exemple 1 :**

Récupération de toutes les dates de parution pour le périodique ‘Le Figaro’ (ark : cb34355551z/date) : [http://gallica.bnf.fr/services/Issues?ark=cb34355551z/date](http://gallica.bnf.fr/services/Issues?ark=cb34355551z/date)

```xml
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
```

Parmi les attributs de la balise `issues` :
* total_issues : nombre total de fascicules de ce titre de périodique.
* uc3 : signale si ce périodique est de type UC3 ou NUM : si un calendrier peut être construit. Valeurs possibles : yes / no. La grande majorité des périodiques sont de type UC3.

Chaque balise `year` contient une année d'édition. Parmi les attributs des balises year :
* num_issues : nombre de fascicules de l’année.

La liste est triée par ordre croissant sur les années de parution.

**Exemple 2 :**

Récupération des identifiants ark des documents numériques de tous les fascicules parus pour le périodique ‘Le Figaro’ (ark : cb34355551z/date) à une date donnée (1854) : [http://gallica.bnf.fr/services/Issues?ark=cb34355551z/date&date=1854](http://gallica.bnf.fr/services/Issues?ark=cb34355551z/date&date=1854)

```xml
<issues compile_time="0:00:01.540" date="1854" list_type="issue" parent_ark="cb34355551z/date">
<issue ark="bpt6k269339p" dayOfYear="92">1854/04/02 (Numéro 1s).</issue>
<issue ark="bpt6k269340m" dayOfYear="92">1854/04/02 (Numéro 1).</issue>
<issue ark="bpt6k2693410" dayOfYear="99">1854/04/09 (Numéro 2).</issue>
<issue ark="bpt6k269342c" dayOfYear="106">1854/04/16 (Numéro 3).</issue>
<issue ark="bpt6k269343r" dayOfYear="113">1854/04/23 (Numéro 4).</issue>
<issue ark="bpt6k2693444" dayOfYear="120">1854/04/30 (Numéro 5).</issue>
<issue ark="bpt6k269345h" dayOfYear="127">1854/05/07 (Numéro 6).</issue>
<issue ark="bpt6k269346w" dayOfYear="134">1854/05/14 (Numéro 7).</issue>
<issue ark="bpt6k2693478" dayOfYear="141">1854/05/21 (Numéro 8).</issue>
</issues>
```

La liste est triée par ordre croissant sur les jours de parution des fascicules.

Chaque fascicule de périodique est identifié par une balise `issue`. Parmi les attributs :
* ark : identifiant ARK du fascicule.
* dayOfYear : date de parution du fascicule. Il s’agit du jour de l’année de parution.

Le contenu texte de la balise est ce que l’on appelle la ‘précision’ du fascicule. Il s’agit de contenu textuel contenant en général le jour de parution (sous la forme année/mois/jour), mais il peut contenir d’autres informations textuelles complémentaires. Il ne faut pas se baser sur le texte pour en déduire année/mois/jour, on peut avoir n’importe quoi (juste le caractère ‘.’ par ex).

##Difficulté

Parsing classique d'un flux xml, pas de difficultés