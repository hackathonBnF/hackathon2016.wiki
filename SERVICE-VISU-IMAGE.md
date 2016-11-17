# Service d'appel des images
## Contexte 

Une fois repéré un document numérique avec un certain nombre d'information, dont la pagination (cf [[service de pagination|SERVICE-VISU-PAGINATION]]), si l'on souhaite visualiser l'image numérique d'une page.

* Sur une page **physique** spécifique du document

On a alors un qualificatif dit de granularité `f` suivi du numéro de page physique spécifique (i.e. le numéro d'ordre du service pagination).

## Exemples

* http://gallica.bnf.fr/ark:/12148/bpt6k96352b/f3.medres pour la page 3
* http://gallica.bnf.fr/ark:/12148/bpt6k96352b/f5.highres pour la page 5
* http://gallica.bnf.fr/ark:/12148/bpt6k96352b/f7.lowres pour la page 7

Par ailleurs :

* le qualificatif `thumbnail` correspond à une image dont un coté correspond aux dimensions 128*192 px
* le qualificatif `lowres` correspond à une image dont un coté correspond aux dimensions 256*384 px
* le qualificatif `medres` correspond à une image dont un coté correspond aux dimensions 512*768 px
* le qualificatif `highres` correspond à une image dont un coté correspond aux dimensions 1024*1536 px


Pour obtenir la page affichée par défaut du document, on n’utilise pas de qualificatif `f` (il s’agit alors de la page correspondant à la balise `firstDisplayedPage` décrite pour le verbe [[Pagination|SERVICE-VISU-PAGINATION]]).

Exemples :

* [http://gallica.bnf.fr/ark:/12148/btv1b6930733g/thumbnail](http://gallica.bnf.fr/ark:/12148/btv1b6930733g/thumbnail)
* [http://gallica.bnf.fr/ark:/12148/btv1b6930733g/lowres](http://gallica.bnf.fr/ark:/12148/btv1b6930733g/lowres)
* [http://gallica.bnf.fr/ark:/12148/btv1b6930733g/medres](http://gallica.bnf.fr/ark:/12148/btv1b6930733g/medres)
* [http://gallica.bnf.fr/ark:/12148/btv1b6930733g/highres](http://gallica.bnf.fr/ark:/12148/btv1b6930733g/highres)
