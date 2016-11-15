#Service de pagination
## Contexte 

J'ai un document numérique et je souhaite récupérer les informations nécessaires pour le parcourir

* Verbe Pagination : http://gallica.bnf.fr/services/Pagination

Ce service renvoie la pagination d'un document.

Un seul paramètre est obligatoire, il s’agit de l’ark de l’identifiant numérique du document.

Le service retourne donc :
* 400 s’il manque le paramètre ark
* 404 si la notice n’est pas trouvée (document non indexé).
* Le flux XML contenant la structure de la pagination du document, accompagnée de certains paramètres récupérés de l’index.

##Exemple :

http://gallica.bnf.fr/services/Pagination?ark=bpt6k5738219s


          <?xml version="1.0" encoding="UTF-8"?>
          <livre>
          <structure>
           <firstDisplayedPage>12</firstDisplayedPage>
           <hasToc>true</hasToc>
           <TocLocation>328</TocLocation>
           <hasContent>true</hasContent>
           <idUPN>NUMM-5738219</idUPN>
          </structure>
          <pages>
           <page>
            <numero>NP</numero>
            <ordre>1</ordre>
            <pagination_type>N</pagination_type>
           </page>
           <page>
            <numero>NP</numero>
            <ordre>2</ordre>
            <pagination_type>N</pagination_type>
           </page>
           …


o	Si le qualifier f n'est pas spécifié dans l'url, l'information de <firstDisplayedPage> sera utilisé pour afficher l'image correspondante au chargement du visualiseur. Si la valeur est < 1, on affiche la première page du document.

o	<hasToc>: true ou false, si le document contient une table des matières (et donc affichage du module de TDM ou pas).

o	<hasContent>: true ou false, si le document contient du texte indexé. Préférer la balise <mode_indexation> d'OAIRecord.

o	<idUPN>: Identifiant numérique du document. Ca tombe bien, pas la peine de le calculer en live.
Chaque information de page est contenue dans une balise <page>, elles mêmes contenues dans une balise <pages>.

o	<numero>: String à afficher dans le module de pagination.

o	<ordre>: numéro de l'image correspondante. Il s'agit de la valeur à rajouter dans le qualifier f lorsqu’on souhaite afficher la page correspondante.

o	<pagination_type>: Informe le module du type de pagination (N comme non paginé, ou A comme Arabe par exemple).

 
Note: dans le cas des documents contenants des légendes (et/ou cartes, images, manuscrits), une balise supplémentaire est rajoutée pour chaque balise <page>:
<page>
<numero>1</numero>
<ordre>1</ordre>
<pagination_type>A</pagination_type>
<legend>
Le Louvre. N ° Atget : 5169. 1905-1906. Photographie positive sur papier aristotype d'après négatif sur verre au gélatinobromure ; 21,6 x 17 cm (épr.). [Cote : BNF - Est. Eo 109b bte 1 ; n ° micr. T039204] \ Opaline 047313
</legend>
</page>

o	<legend>: il s'agit donc de la légende à afficher pour cette page.
