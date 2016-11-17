#API AU DOCUMENT
##Contexte

À partir d'un document trouvé via l’API de recherche ou de l'interface Gallica, l’API Document (non standardisée) permet de récupérer un certain nombre d'informations (métadonnées) pour pouvoir exploiter la ressource numérique.

Le dénominateur commun de ces service est l’ark du document numérique située dans la balise `dc:identifier` du retour du service SRU dont le contenu débute par `http://gallica.bnf.fr/ark:/12148/`

####Exemple
```xml
<oai_dc:dc>
    <dc:contributor>Kauffmann, P.. Illustrateur</dc:contributor>
    <dc:creator>Haurigot, Georges. Auteur du texte</dc:creator>
    <dc:format>1 vol. (227 p.) : ill. ; 26 cm</dc:format>
    <dc:format>application/pdf</dc:format>
    <dc:format>Nombre total de vues : 240</dc:format>
    <!-- LA BALISE DC:IDENTIFIER -->
    <dc:identifier>http://gallica.bnf.fr/ark:/12148/bpt6k9633077k</dc:identifier>
    <!-- LA BALISE DC:IDENTIFIER -->
    <dc:language>fre</dc:language>
    <dc:language>français</dc:language>
    <dc:publisher>Paris ()</dc:publisher>
    <dc:publisher>
        Charavay, Mantoux, Martin, Librairie d'éducation de la jeunesse ()
    </dc:publisher>
    <dc:relation>
    Notice du catalogue : http://catalogue.bnf.fr/ark:/12148/cb444319122
    </dc:relation>
    <dc:rights>domaine public</dc:rights>
    <dc:rights>public domain</dc:rights>
    <dc:source>
    Bibliothèque nationale et universitaire de Strasbourg, 2015-256233
    </dc:source>
    <dc:title>
    Les malices de Gaspard (10e série) / Par Georges Haurigot ; Illustrations de P. Kauffmann
    </dc:title>
    <dc:type>text</dc:type>
    <dc:type>monographie imprimée</dc:type>
    <dc:type>printed monograph</dc:type>
</oai_dc:dc>
```

Une particularité pour la recherche d’un périodique : elle n’est utilisable que si l’ark de la balise `dc:identifier` ci-dessus se finit par "/date"


Les services de cette API sont les suivants : 
* [[Recherche dans le cas d'un périodique|SERVICE-VISU-ISSUES]]
* [[Information bibliographique par notice OAI|SERVICE-VISU-OAIRECORD]]
* [[Pagination du document|SERVICE-VISU-PAGINATION]]
* [[Affichage d’une image du document|SERVICE-VISU-IMAGE]]
* [[Occurrences de recherche|SERVICE-VISU-CONTENTSEARCH]]
* [[Table des matières|SERVICE-VISU-TOC]]