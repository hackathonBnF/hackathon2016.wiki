# API DATA

## Contexte

Le projet data.bnf.fr a pour but de rendre les données de la BnF plus utiles sur le Web. Il permet de rassembler autour de ses pages auteur, œuvre, thème et autres des ressources de la Bibliothèque nationale de France, ainsi que des ressources extérieures. Ces pages articulent les différents contenus, liens et services que la BnF fournit sur Internet. Mis en ligne en juillet 2011, data.bnf.fr continue d’évoluer et de s’accroître.

data.bnf.fr permet :
- d’accéder aux ressources de la BnF directement depuis une page Web, sans connaître préalablement les services de la BnF ;
- de s’orienter dans les ressources de la BnF et de trouver éventuellement des ressources extérieures.

L’objectif est donc de valoriser la richesse des fonds de la BnF sur le Web et de servir de pivot entre les différentes ressources. data.bnf.fr est au service des autres applications de la BnF. Enfin, le projet s’inscrit dans une démarche d’ouverture de la BnF au Web de données et d’adoption des standards du Web sémantique.

## API data.bnf.fr

Elle permet de récupérer les informations des différentes unités documentaires au format RDF.

Il est à noter que les données présentes dans data.bnf.fr peuvent en intégralité être importées sous forme de dumps. 

La page http://data.bnf.fr/semanticweb fournit les liens correspondants et toutes les informations sur les données et les formats.


### URL d'accès

http://data.bnf.fr

### Exemples

* rdf en xml : http://data.bnf.fr/11916418/moliere/rdf.xml
* rdf en xml : http://data.bnf.fr/11916418/moliere/rdf.nt
* rdf en xml : http://data.bnf.fr/11916418/moliere/rdf.n3
* rdf en json-ld : http://data.bnf.fr/11916418/moliere/rdf.xml
* données en json : http://data.bnf.fr/11916418/moliere/rdf.xml

## SparQL EndPoint

En plus du site web statique, data.bnf.fr met à disposition une base de données interrogeable en SparQL.

### URL d'accès

http://data.bnf.fr/sparql

### Exemples

* Toutes les éditions du _Médecin malgré lui_ de Molière (réponse en rdf-xml) : http://data.bnf.fr/sparql?default-graph-uri=&query=SELECT+DISTINCT+%3Fedition+%3Ftitre+%3Fdate+%3Fediteur%0D%0AWHERE+{%0D%0A++%3Chttp%3A%2F%2Fdata.bnf.fr%2Fark%3A%2F12148%2Fcb12258414j%3E+foaf%3Afocus+%3FOeuvre+.%0D%0A++%3Fedition+rdarelationships%3AworkManifested+%3FOeuvre.%0D%0A++OPTIONAL{%0D%0A++++%3Fedition+dcterms%3Adate+%3Fdate%0D%0A++}OPTIONAL{%0D%0A++++%3Fedition+dcterms%3Atitle+%3Ftitre%0D%0A++}OPTIONAL{%0D%0A++++%3Fedition+dcterms%3Apublisher+%3Fediteur%0D%0A++}%0D%0A}&format=application%2Frdf%2Bxml&timeout=0&should-sponge=&debug=on

* Le lien dans Gallica du _Médecin malgré lui_ de Molière (réponse en json) : http://data.bnf.fr/sparql?default-graph-uri=&query=SELECT+DISTINCT+%3Ftitle+%3FURLGallica%0D%0AWHERE+{%0D%0A++%3Chttp%3A%2F%2Fdata.bnf.fr%2Fark%3A%2F12148%2Fcb30958738h%3E+rdarelationships%3AelectronicReproduction+%3FURLGallica%3B%0D%0A++++dcterms%3Atitle+%3Ftitle.%0D%0A}&format=application%2Fjson&timeout=0&should-sponge=&debug=on


 