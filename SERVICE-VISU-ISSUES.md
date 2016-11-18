#Service de Recherche Périodique
## Contexte

Ce service permet de récupérer les années de parution d’un périodique transmis en paramètre.
* Verbe `Issues` : http://gallica.bnf.fr/services/Issues

Ce service permet de récupérer les années de parution d’un périodique transmis en paramètre.

Paramètres :
* ark : identifiant ARK du périodique, de la forme « ark:/12148/cb32798952c/date ».
* date : date pour laquelle on souhaite récupérer les fascicules.

Renvoie :
* sans paramètre `date`, le service renvoie la liste complète des années où il existe au moins un fascicule consultable, triée par année.
* avec paramètre `date`, le service renvoie tous les fascicules consultables, triés par jour de parution.


**Exemple 1 :**

Récupération de toutes les dates de parution pour le périodique ‘Le Journal de Toto’ (ark : ark:/12148/cb32798952c/date) : [http://gallica.bnf.fr/services/Issues?ark=ark:/12148/cb32798952c/date](http://gallica.bnf.fr/services/Issues?ark=ark:/12148/cb32798952c/date)

```xml
<issues compile_time="0:00:00.327" list_type="years" parent_ark="ark:/12148/cb32798952c/date" total_issues="62" uc3="no">
    <year>1937</year>
    <year>1938</year>
</issues>
```

Parmi les attributs de la balise `issues` :
* `total_issues` : nombre total de fascicules de ce titre de périodique.
* `uc3` : signale si ce périodique est de type UC3 ou NUM : si un calendrier peut être construit. Valeurs possibles : yes / no. La grande majorité des périodiques sont de type UC3.

Chaque balise `year` contient une année d'édition. 

La liste est triée par ordre croissant sur les années de parution.

**Exemple 2 :**

Récupération des identifiants ark des documents numériques de tous les fascicules parus pour le périodique ‘Le Journal de Toto’ (ark : ark:/12148/cb32798952c/date) à une date donnée (1937) : [http://gallica.bnf.fr/services/Issues?ark=ark:/12148/cb32798952c/date&date=1937](http://gallica.bnf.fr/services/Issues?ark=ark:/12148/cb32798952c/date&date=1937)

```xml
<?xml version="1.0" encoding="UTF-8"?><issues compile_time="0:00:01.483" date="1937" list_type="issue" parent_ark="cb32798952c/date">
	<issue ark="bpt6k5505325m" dayOfYear="77">1937/03/18 (A1,N2).</issue>
	<issue ark="bpt6k5509212w" dayOfYear="84">1937/03/25 (A1,N3).</issue>
	<issue ark="bpt6k5509226x" dayOfYear="91">1937/04/01 (A1,N4).</issue>
	<issue ark="bpt6k5509221v" dayOfYear="98">1937/04/08 (A1,N5).</issue>
	<issue ark="bpt6k5509234g" dayOfYear="105">1937/04/15 (A1,N6).</issue>
	<issue ark="bpt6k55092406" dayOfYear="112">1937/04/22 (A1,N7).</issue>
	<issue ark="bpt6k5509246p" dayOfYear="119">1937/04/29 (A1,N8).</issue>
	<issue ark="bpt6k5509250k" dayOfYear="126">1937/05/06 (A1,N9).</issue>
	<issue ark="bpt6k55092562" dayOfYear="133">1937/05/13 (A1,N10).</issue>
	<issue ark="bpt6k5509264m" dayOfYear="140">1937/05/20 (A1,N11).</issue>
	<issue ark="bpt6k5509271r" dayOfYear="147">1937/05/27 (A1,N12).</issue>
	<issue ark="bpt6k55092740" dayOfYear="154">1937/06/03 (A1,N13).</issue>
	<issue ark="bpt6k55092792" dayOfYear="161">1937/06/10 (A1,N14).</issue>
	<issue ark="bpt6k5509284c" dayOfYear="168">1937/06/17 (A1,N15).</issue>
	<issue ark="bpt6k5509289f" dayOfYear="175">1937/06/24 (A1,N16).</issue>
	<issue ark="bpt6k5509294r" dayOfYear="182">1937/07/01 (A1,N17).</issue>
	<issue ark="bpt6k5509299t" dayOfYear="189">1937/07/08 (A1,N18).</issue>
	<issue ark="bpt6k55093038" dayOfYear="196">1937/07/15 (A1,N19).</issue>
	<issue ark="bpt6k5509308b" dayOfYear="203">1937/07/22 (A1,N20).</issue>
	<issue ark="bpt6k55093142" dayOfYear="210">1937/07/29 (A1,N21).</issue>
	<issue ark="bpt6k55093194" dayOfYear="217">1937/08/05 (A1,N22).</issue>
	<issue ark="bpt6k55093231" dayOfYear="224">1937/08/12 (A1,N23).</issue>
	<issue ark="bpt6k55093268" dayOfYear="231">1937/08/19 (A1,N24).</issue>
	<issue ark="bpt6k55093305" dayOfYear="238">1937/08/26 (A1,N25).</issue>
	<issue ark="bpt6k55093357" dayOfYear="245">1937/09/02 (A1,N26).</issue>
	<issue ark="bpt6k5509338g" dayOfYear="252">1937/09/09 (A1,N27).</issue>
	<issue ark="bpt6k5509340j" dayOfYear="259">1937/09/16 (A1,N28).</issue>
	<issue ark="bpt6k5509342c" dayOfYear="266">1937/09/23 (A1,N29).</issue>
	<issue ark="bpt6k55093446" dayOfYear="273">1937/09/30 (A1,N30).</issue>
	<issue ark="bpt6k55093461" dayOfYear="280">1937/10/07 (A1,N31).</issue>
	<issue ark="bpt6k5509348v" dayOfYear="287">1937/10/14 (A1,N32).</issue>
	<issue ark="bpt6k5509350x" dayOfYear="294">1937/10/21 (A1,N33).</issue>
	<issue ark="bpt6k55093535" dayOfYear="301">1937/10/28 (A1,N34).</issue>
	<issue ark="bpt6k55093550" dayOfYear="308">1937/11/04 (A1,N35).</issue>
	<issue ark="bpt6k55093587" dayOfYear="315">1937/11/11 (A1,N36).</issue>
	<issue ark="bpt6k55093609" dayOfYear="322">1937/11/18 (A1,N37).</issue>
	<issue ark="bpt6k5509363j" dayOfYear="329">1937/11/25 (A1,N38).</issue>
	<issue ark="bpt6k5509365c" dayOfYear="336">1937/12/02 (A1,N39).</issue>
	<issue ark="bpt6k5509370p" dayOfYear="343">1937/12/09 (A1,N40).</issue>
	<issue ark="bpt6k55093713" dayOfYear="350">1937/12/16 (A1,N41).</issue>
	<issue ark="bpt6k5509373x" dayOfYear="357">1937/12/23 (A1,N42).</issue>
	<issue ark="bpt6k5509375r" dayOfYear="364">1937/12/30 (A1,N43).</issue>
</issues>
```

La liste est triée par ordre croissant sur les jours de parution des fascicules.

Chaque fascicule de périodique est identifié par une balise `issue`. Parmi les attributs :
* `ark` : identifiant ARK du fascicule.
* `dayOfYear` : date de parution du fascicule. Il s’agit du jour de l’année de parution.

Le contenu texte de la balise est ce que l’on appelle la ‘précision’ du fascicule. Il s’agit de contenu textuel contenant en général le jour de parution (sous la forme année/mois/jour), mais il peut contenir d’autres informations textuelles complémentaires. Il ne faut pas se baser sur le texte pour en déduire année/mois/jour, on peut avoir n’importe quoi (juste le caractère ‘.’ par ex).

##Difficulté

Parsing classique d'un flux xml, pas de difficultés