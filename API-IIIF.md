# API IIIF
## Contexte
L'API IIIF (pour International Image Interoperability Framework) est une API standardisée par le consortium IIIF ayant comme objectif de permettre la manipulation homogène d'images indépendamment de leurs localisations physiques et des établissements qui les hébergent. 

Il s'agit de définir, pour des grands entrepôts de documents numériques des interfaces permettant l'interopérabilité de leurs images (manuscrits, photographies, estampes, pages de livre) en fournissant des métadonnées sur ces documents et des verbes de manipulation des images.

La Bibliothèque nationale de France, en tant que participant à cette communauté IIIF, propose l'accès à l'intégralité des images qui composent sa bibliothèque numérique [Gallica](http://gallica.bnf.fr), ce qui représente plus de 3,5 millions de documents et plus de 100 millions d'images.

L'API IIIF contient plusieurs ensembles de spécifications : 
* L'API Image 
* L'API Présentation 
* L'API de recherche
* L'API d'authentification (_draft_)


## Documentation
La documentation complète de l'API est présentée sur le site du consortium : [http://iiif.io](http://iiif.io)
Les restrictions à la BnF sont les suivantes : 
* L'API Image (actuellement en version 2.1 de la spécification) - **API implémentée en version 2.0 à la BnF**
* L'API Présentation (actuellement en version 2.1 de la spécification) - **API implémentée en version 2.0 à la BnF**
* L'API de recherche (actuellement en version 1.0 de la spécification) - **API non implémentée à la BnF**


### API Images
L'API images est une API Restfull. Pour l'utiliser, il est nécessaire d'utiliser le format suivant : 
`{scheme}://{server}{/prefix}/{identifier}/{region}/{size}/{rotation}/{quality}.{format}
`

## Difficultés
## Clients de l'API