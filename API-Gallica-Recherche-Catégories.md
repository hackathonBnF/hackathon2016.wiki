# Le service d'affinage CATEGORIES
## Contexte

J'ai effectué une recherche via l'API SRU et je veux pouvoir affiner ma recherche en fonction de critères prédéfinis.
Pour cela le service categories permet d’agréger des informations sur la requête initiale.

Le services s'interroge de la sorte : 

http://gallica.bnf.fr/services/Categories?SRU=

le paramètre SRU est en fait une requête écrite en CQL (cf [API GALLICA DE RECHERCHE SRU](https://github.com/hackathonBnF/hackathon2016/wiki/API-GALLICA-RECHERCHE-SRU) dans la section "Les mots clé implémentés en CQL")

Si ma requête SRU était la suivante : [http://gallica.bnf.fr/SRU?operation=searchRetrieve&version=1.2&query=gallica all "toto"](http://gallica.bnf.fr/SRU?operation=searchRetrieve&version=1.2&query=gallica%20all%20%22toto%22)

Alors je vais appeler mon service Categories de la sorte : 
[http://gallica.bnf.fr/services/Categories?SRU=%28gallica%20all%20%22toto%22%29](http://gallica.bnf.fr/services/Categories?SRU=%28gallica%20all%20%22toto%22%29)

Ce service va alors renvoyer un flux au format JSON

les informations sont regroupées selon les critères suivants : 
* provenance : information sur la provenance numérique du document
* language : information sur les langues trouvées pour une requête
* sdewey : il s'agit ici des sous catégories thématique dewey. Le domaine thématique  du livre
* century : la répartition par siècle d'édition 
* typedoc : la répartition par type de doc
* date : la répartition par années d'édition 
* free_access : la répartition par document libre ou sous conditions
* creator : la répartition par auteurs
* nqamoyen : le nombre de document disposant d'un mode texte

le nombre d'éléments rendus par critère est de 20 au maximum, ainsi des critères comme language, provenance, date et creator peuvent ne pas être exhaustifs contrairement à typedoc, free_access et nqamoyen qui ne peuvent ramener plus de 20 entrées.

les informations pour chaque enregistrement du flux json ont ce format 
"howMany":xxx,"value":"valeur du critère","cleanValue":"la valeur pour la requête","libelleValue":"le libellé d'affichge"

* howmany : c'est le nombre de documents repondant à ce critère(cette valeur est une approximation calculée par le moteur ainsi le nombre de résultats après affinage de la requête peut être différent)
* valeur : c'est le critère
* cleanValue : c'est la valeur nécessaire pour générér une sous requête pour le critère en question
* libelleValue : il s'agit du libellé d'affiche pour garder une cohérence sur les valeur du site web et les consommateur de cet API. Si cette information n'est pas remplie c'est que la valeur de cleanValue est suffisante pour l'affichage

le mapping critère api categories vers critères cql sru 
* provenance -> provenance
* language -> dc.language
* sdewey -> sdewey
* century -> century
* typedoc -> dc.type
* date -> dc.date
* free_access -> access
* creator -> dc.creator
* nqamoyen -> ocr.quality


ainsi si je reprend mon exemple précédent le flux json en sortie du service Catégories

>[{"howMany":24839,"value":"provenance","cleanValue":"bnf.fr","libelleValue":"Gallica"},{"howMany":46,"value":"provenance","cleanValue":"erara.ch","libelleValue":"e-rara.ch"},{"howMany":2,"value":"provenance","cleanValue":"biusante.parisdescartes.fr","libelleValue":"Medic@"},{"howMany":1,"value":"provenance","cleanValue":"biusante.image.parisdescartes.fr","libelleValue":"Banque d\u0027images - BIU Santé"},{"howMany":1,"value":"provenance","cleanValue":"tolosana","libelleValue":"Tolosana - Université de Toulouse"},{"howMany":1,"value":"provenance","cleanValue":"bmmontpellier","libelleValue":"Montpellier Méditerranée Métropole"},{"howMany":1,"value":"provenance","cleanValue":"numerique.bibliotheque.toulouse.fr","libelleValue":"Bibliothèque municipale de Toulouse"},{"howMany":1,"value":"provenance","cleanValue":"mediachaum","libelleValue":"Médiathèque de Chaumont"},{"howMany":1,"value":"provenance","cleanValue":"bm-dijon","libelleValue":"Bibliothèque municipale de Dijon"},{"howMany":22207,"value":"language","cleanValue":"fre","libelleValue":""},{"howMany":1993,"value":"language","cleanValue":"lat","libelleValue":""},{"howMany":128,"value":"language","cleanValue":"mul","libelleValue":""},{"howMany":83,"value":"language","cleanValue":"ger","libelleValue":""},{"howMany":82,"value":"language","cleanValue":"eng","libelleValue":""},{"howMany":64,"value":"language","cleanValue":"frm","libelleValue":""},{"howMany":49,"value":"language","cleanValue":"ita","libelleValue":""},{"howMany":41,"value":"language","cleanValue":"spa","libelleValue":""},{"howMany":33,"value":"language","cleanValue":"grc","libelleValue":""},{"howMany":26,"value":"language","cleanValue":"fro","libelleValue":""},{"howMany":15,"value":"language","cleanValue":"jpn","libelleValue":""},{"howMany":9,"value":"language","cleanValue":"mis","libelleValue":""},{"howMany":7,"value":"language","cleanValue":"oci","libelleValue":""},{"howMany":6,"value":"language","cleanValue":"chi","libelleValue":""},{"howMany":6,"value":"language","cleanValue":"baq","libelleValue":""},{"howMany":5,"value":"language","cleanValue":"pro","libelleValue":""},{"howMany":4,"value":"language","cleanValue":"roa","libelleValue":""},{"howMany":4,"value":"language","cleanValue":"ara","libelleValue":""},{"howMany":4,"value":"language","cleanValue":"zxx","libelleValue":""},{"howMany":3,"value":"language","cleanValue":"heb","libelleValue":""},{"howMany":3,"value":"language","cleanValue":"dut","libelleValue":""},{"howMany":2,"value":"language","cleanValue":"frd","libelleValue":""},{"howMany":2,"value":"language","cleanValue":"rus","libelleValue":""},{"howMany":1,"value":"language","cleanValue":"epo","libelleValue":""},{"howMany":1,"value":"language","cleanValue":"gmh","libelleValue":""},{"howMany":1,"value":"language","cleanValue":"cpf","libelleValue":""},{"howMany":1,"value":"language","cleanValue":"gre","libelleValue":""},{"howMany":1,"value":"language","cleanValue":"gez","libelleValue":""},{"howMany":1,"value":"language","cleanValue":"tur","libelleValue":""},{"howMany":2565,"value":"sdewey","cleanValue":"34","libelleValue":""},{"howMany":2061,"value":"sdewey","cleanValue":"61","libelleValue":""},{"howMany":1976,"value":"sdewey","cleanValue":"944","libelleValue":""},{"howMany":1944,"value":"sdewey","cleanValue":"84","libelleValue":""},{"howMany":1302,"value":"sdewey","cleanValue":"35","libelleValue":""},{"howMany":1059,"value":"sdewey","cleanValue":"80","libelleValue":""},{"howMany":980,"value":"sdewey","cleanValue":"33","libelleValue":""},{"howMany":677,"value":"sdewey","cleanValue":"07","libelleValue":""},{"howMany":674,"value":"sdewey","cleanValue":"90","libelleValue":""},{"howMany":607,"value":"sdewey","cleanValue":"20","libelleValue":""},{"howMany":536,"value":"sdewey","cleanValue":"94","libelleValue":""},{"howMany":532,"value":"sdewey","cleanValue":"32","libelleValue":""},{"howMany":518,"value":"sdewey","cleanValue":"50","libelleValue":""},{"howMany":454,"value":"sdewey","cleanValue":"30","libelleValue":""},{"howMany":435,"value":"sdewey","cleanValue":"63","libelleValue":""},{"howMany":430,"value":"sdewey","cleanValue":"92","libelleValue":""},{"howMany":416,"value":"sdewey","cleanValue":"37","libelleValue":""},{"howMany":408,"value":"sdewey","cleanValue":"91","libelleValue":""},{"howMany":389,"value":"sdewey","cleanValue":"87","libelleValue":""},{"howMany":356,"value":"sdewey","cleanValue":"70","libelleValue":""},{"howMany":3,"value":"century","cleanValue":"11","libelleValue":"XIe siècle"},{"howMany":3,"value":"century","cleanValue":"12","libelleValue":"XIIe siècle"},{"howMany":3,"value":"century","cleanValue":"13","libelleValue":"XIIIe siècle"},{"howMany":7,"value":"century","cleanValue":"14","libelleValue":"XIVe siècle"},{"howMany":32,"value":"century","cleanValue":"15","libelleValue":"XVe siècle"},{"howMany":259,"value":"century","cleanValue":"16","libelleValue":"XVIe siècle"},{"howMany":803,"value":"century","cleanValue":"17","libelleValue":"XVIIe siècle"},{"howMany":1446,"value":"century","cleanValue":"18","libelleValue":"XVIIIe siècle"},{"howMany":14223,"value":"century","cleanValue":"19","libelleValue":"XIXe siècle"},{"howMany":7674,"value":"century","cleanValue":"20","libelleValue":"XXe siècle"},{"howMany":43,"value":"century","cleanValue":"21","libelleValue":"XXIe siècle"},{"howMany":20746,"value":"typedoc","cleanValue":"monographies","libelleValue":""},{"howMany":3997,"value":"typedoc","cleanValue":"periodiques","libelleValue":""},{"howMany":57,"value":"typedoc","cleanValue":"manuscrits","libelleValue":""},{"howMany":33,"value":"typedoc","cleanValue":"images","libelleValue":""},{"howMany":31,"value":"typedoc","cleanValue":"partitions","libelleValue":""},{"howMany":22,"value":"typedoc","cleanValue":"sonores","libelleValue":""},{"howMany":7,"value":"typedoc","cleanValue":"cartes","libelleValue":""},{"howMany":24893,"value":"free_access","cleanValue":"fayes","libelleValue":"Libre"},{"howMany":24556,"value":"nqamoyen","cleanValue":"Texte disponible","libelleValue":"Disponible"},{"howMany":1,"value":"date","cleanValue":"2012","libelleValue":""},{"howMany":1,"value":"date","cleanValue":"2011","libelleValue":""},{"howMany":1,"value":"date","cleanValue":"2010","libelleValue":""},{"howMany":5,"value":"date","cleanValue":"2009","libelleValue":""},{"howMany":4,"value":"date","cleanValue":"2008","libelleValue":""},{"howMany":2,"value":"date","cleanValue":"2007","libelleValue":""},{"howMany":2,"value":"date","cleanValue":"2006","libelleValue":""},{"howMany":6,"value":"date","cleanValue":"2005","libelleValue":""},{"howMany":5,"value":"date","cleanValue":"2004","libelleValue":""},{"howMany":4,"value":"date","cleanValue":"2003","libelleValue":""},{"howMany":5,"value":"date","cleanValue":"2002","libelleValue":""},{"howMany":7,"value":"date","cleanValue":"2001","libelleValue":""},{"howMany":40,"value":"date","cleanValue":"2000","libelleValue":""},{"howMany":43,"value":"date","cleanValue":"1999","libelleValue":""},{"howMany":49,"value":"date","cleanValue":"1998","libelleValue":""},{"howMany":58,"value":"date","cleanValue":"1997","libelleValue":""},{"howMany":58,"value":"date","cleanValue":"1996","libelleValue":""},{"howMany":60,"value":"date","cleanValue":"1995","libelleValue":""},{"howMany":60,"value":"date","cleanValue":"1994","libelleValue":""},{"howMany":61,"value":"date","cleanValue":"1993","libelleValue":""},{"howMany":164,"value":"creator","cleanValue":"Institut national de la statistique et des études économiques (France). Auteur du texte","libelleValue":""},{"howMany":81,"value":"creator","cleanValue":"Cicéron (0106-0043 av. J.-C.)","libelleValue":""},{"howMany":63,"value":"creator","cleanValue":"France. Ministère des affaires étrangères (1588-2007). Auteur du texte","libelleValue":""},{"howMany":62,"value":"creator","cleanValue":"France","libelleValue":""},{"howMany":56,"value":"creator","cleanValue":"France. Auteur du texte","libelleValue":""},{"howMany":49,"value":"creator","cleanValue":"Molière (1622-1673)","libelleValue":""},{"howMany":46,"value":"creator","cleanValue":"Cicéron (0106-0043 av. J.-C.). Auteur du texte","libelleValue":""},{"howMany":37,"value":"creator","cleanValue":"Verne, Jules (1828-1905). Auteur du texte","libelleValue":""},{"howMany":33,"value":"creator","cleanValue":"France. Ministère de la guerre (1791-1936). Auteur du texte","libelleValue":""},{"howMany":33,"value":"creator","cleanValue":"Racine, Jean (1639-1699)","libelleValue":""},{"howMany":26,"value":"creator","cleanValue":"Église catholique","libelleValue":""},{"howMany":25,"value":"creator","cleanValue":"Virgile (0070-0019 av. J.-C.)","libelleValue":""},{"howMany":25,"value":"creator","cleanValue":"Boileau, Nicolas (1636-1711)","libelleValue":""},{"howMany":24,"value":"creator","cleanValue":"Algérie (Période coloniale). Auteur du texte","libelleValue":""},{"howMany":23,"value":"creator","cleanValue":"Malot, Hector (1830-1907)","libelleValue":""},{"howMany":22,"value":"creator","cleanValue":"Bibliothèque nationale (France). Auteur du texte","libelleValue":""},{"howMany":20,"value":"creator","cleanValue":"Indochine française","libelleValue":""},{"howMany":19,"value":"creator","cleanValue":"Kock, Paul de (1793-1871)","libelleValue":""},{"howMany":19,"value":"creator","cleanValue":"O\u0027Monroy, Richard (1849-1916)","libelleValue":""},{"howMany":18,"value":"creator","cleanValue":"Fénelon, François de (1651-1715)","libelleValue":""}]



je pourrai alors affiner ma requête SRU initiale en fabriquant des bouts de requête CQL supplémentaire à ajouter à la requête initiale

exemple dans le flux ci-dessus j'ai une entrée comme suit  : 

{"howMany":57,"value":"typedoc","cleanValue":"manuscrits","libelleValue":""}

cela veut dire que dans ma requête initale j'ai 57 documents qui sont des manuscrits. Si je veux pouvoir affiner ma requête initiale pour ne récupérer que ces manuscrits, la requête cql à écrire est la suivante:
Je reprends ma requête du service SRU : gallica all "toto"
En appliquant le mapping critère Categories vers cql
j'écrit dc.type adj "manuscrits"
Je concatène les deux avec l'opérateur "and" et je fais une requête SRU
[http://gallica.bnf.fr/SRU?operation=searchRetrieve&version=1.2&query=gallica all "toto" and  dc.type adj "manuscrits"](http://gallica.bnf.fr/SRU?operation=searchRetrieve&version=1.2&query=gallica%20all%20%22toto%22%20and%20dc.type%20adj%20%22manuscrits%22)
Je n'ai alors plus que les document de type manuscrits pour la requête initiale.


## Difficulté
Parsing classique d'un flux json, pas de difficulté