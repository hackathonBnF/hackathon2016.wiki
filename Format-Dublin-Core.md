# Contexte d'utilisation
Le format Dublin Core est utilisé : 
* dans les entrepôts [[OAI-PMH|API-OAI-PMH]] de la BnF : OAI-NUM qui décrit les documents numérisés disponibles dans la bibliothèque numérique Gallica, et OAI-CAT qui contient les notices descriptives du catalogue général.
* pour interroger les collections de Gallica via le protocole [[SRU|API-SRU]]

# Présentation
Le Dublin Core simple propose 15 attributs, facultatifs et répétables :

* Contenu :
 * Titre dc:title
 * Sujet dc:subject
 * Description dc:description
 * Source, origine de l'information dc:source 
 * Langue dc:language 
 * Relation avec d'autres ressources dc:relation
 * Couverture chronologique et géographique dc:coverage

* Propriété intellectuelle :
 * Auteur cd:creator
 * Contributeur dc:contributor
 * Editeur dc:publisher
 * Droits, conditions d'utilisation dc:rights

* Instanciation :
 * Date dc:date
 * Type de document (texte, image, son, etc.) dc:type 
 * Format dc:format
 * Identifiant dc:identifier (voir ici l'utilisation des [identifiants](https://github.com/hackathonBnF/hackathon2016/wiki/Identifiants-%3A-ark%2C-ISSN%2C-ISNI) à la BnF)

# Documentation
[Site officiel du Dublin Core] (http://dublincore.org/documents/dces/), présentation des [15 éléments] (http://dublincore.org/documents/dces/)

[Guide d'utilisation du Dublin Core à la BnF] (http://www.bnf.fr/documents/guide_dublin_core_bnf_2008.pdf), décrivant notamment les choix d'implémentation spécifiques à l'établissement 

# Exemple

