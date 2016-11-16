# ark

## Contexte d'utilisation

Pour identifier les objets de manière pérenne, la BnF utilise le système d'identifiants ARK (Archival Resource Key) mis en place par la California Digital Library (CDL). Il peut s'agir d'objets de tous types, physiques (table, livre), numériques (livre numérisé…) ou même immatériels (concepts, …).

Pour comprendre la structure et l'utilisation des ARK à la BnF : http://www.bnf.fr/fr/professionnels/issn_isbn_autres_numeros/a.ark.html

## Documentation

[Spécification ARK] (https://tools.ietf.org/id/draft-kunze-ark-15.txt)

## Exemples

# ISSN

## Contexte d'utilisation

### L'ISSN, un numéro identifiant
L’ISSN (International Standard Serial Number) est un code international normalisé régi par la norme ISO 3297 : 2007.

Il permet d’identifier de manière univoque toute publication en série, indépendamment du pays d’édition, de la langue de publication, de l’alphabet, de la fréquence de parution, et du support (imprimé, ressource en ligne, cédérom, DVD-ROM, DVD vidéo, CD audio...).

Toujours précédé du sigle ISSN, ce numéro se présente sous la forme de 2 séquences de 4 chiffres séparées par un tiret (exemple : ISSN 1292-8399).

En cas d’homonymie avec une publication déjà numérotée, on construit une forme de titre unique (ou titre-clé) en ajoutant entre parenthèses des éléments qui qualifient le titre à numéroter. C’est le couple constitué de l’ISSN et du titre clé qui garantit l’identification de la publication.

### Domaine d’application de l'ISSN
L’ISSN s’applique aux titres mis à disposition du public et dont la fin de parution n’est pas programmée à l’avance dans le plan de publication (ressources continues).

Il concerne les ressources publiées sous forme d’une succession de livraisons, numéros ou volumes distincts (publications en série) et celles qui intègrent des mises à jour sans les distinguer formellement du reste de la publication (ressources intégratrices permanentes).

L’ISSN concerne les publications gratuites ou payantes, en cours ou ayant cessé de paraître, en ligne ou diffusées sur supports physiques (imprimé, DVD-ROM, DVD vidéo, CD audio).

Il s’applique aux types de publication suivants :

    journaux, magazines, bulletins, lettres d’information, revues et autres périodiques
    collections éditoriales (de livres, de DVD vidéo, de cédéroms)
    rapports, annuaires, répertoires, mémoires, actes de colloque et de congrès dont le titre est récurrent
    publications à feuillets mobiles à mise à jour
    bases de données à mise à jour
    sites web
    bloc-notes (blogs)
    wikis

Les reproductions numériques de périodiques imprimés ayant cessé de paraître peuvent également recevoir un ISSN distinct de celui de l'édition originale.

### Relations entre l’ISSN et d’autres identifiants

* ISSN-L

Lorsqu’une publication est éditée sur plusieurs supports, l’attribution d’un ISSN de liaison permet de les regrouper facilement et de faciliter la gestion de contenu.

* ISBN

ISSN et ISBN peuvent coexister pour :

    les collections : chaque volume d’une collection de livres porte à la fois son propre ISBN et l’ISSN correspondant au titre de la collection à laquelle il appartient
    les publications à feuillets mobiles à mise à jour : les publications à reliure mobile sont identifiées à la fois par un ISBN qui correspond au seul volume de base et par un ISSN qui correspond à l’ensemble de la publication
    les annuaires : chaque nouvelle édition d’un annuaire porte un ISBN mais aussi l’ISSN correspondant au titre de l’annuaire

* DOI

Le DOI qui permet d’identifier toute ressource numérique peut intégrer l’ISSN. L’ISSN d’une revue scientifique en ligne peut figurer dans le DOI des articles qui le composent.

## Documentation

[Manuel de l'ISSN](http://www.issn.org/wp-content/uploads/2015/01/ISSNManual_FRA2014_23-01-2015-21.pdf)

## Exemples

# ISNI

## Contexte d'utilisation

L’ISNI est un code international normalisé servant à identifier de manière univoque, sur le long terme et à l’échelle internationale, les personnes et les organismes. La BnF participe à la création et au maintien de cet identifiant et l’intègre dans ses propres données.

### Périmètre
L’ISNI est le code international normalisé des noms. Il est défini par la norme ISO 27729:2012.

Il permet d’identifier au niveau international les identités publiques des personnes ou des organismes impliqués dans la création, la production, la gestion et la distribution de contenus intellectuels et artistiques ou faisant l’objet de ces contenus. Les personnes identifiées peuvent être, par exemple, l’auteur, l’éditeur, le traducteur, l’illustrateur ou le sujet d’une œuvre.

L’ISNI se révèle particulièrement utile pour différencier les homonymes. 

On appelle « identité publique » une identité que toute partie prenante affiche publiquement dans les chaînes de création, production, gestion et distribution des contenus.

Pour une personne ou collectivité utilisant plusieurs identités publiques (par exemple un nom réel et un pseudonyme) un identifiant ISNI distinct est associé à chacune de ces identités. 

Chaque identité publique se voit attribuer un seul identifiant, indépendamment du type de contribution et du domaine d'activité.

### Fonctionnalités et principes d'attribution
Un numéro ISNI est composé de 16 chiffres (regroupés en quatre segments), dont le dernier est un chiffre de contrôle. Ce numéro est non signifiant (établi sur le mode aléatoire).
Exemple : ISNI 1422 4586 3573 0476

ISNI répond aux fonctionnalités requises des identifiants sur le Web : il est unique, pérenne et peut être cliquable.

L’attribution des ISNI se fonde sur des données riches fournies par des contributeurs de multiples domaines (musique, recherche scientifique, littérature, cinéma, spectacle vivant, etc.) et investis de missions diverses (sociétés de gestion de droits, bibliothèques, distributeurs, etc.).

Des données telles que le nom, les dates biographiques, les titres associés, provenant des différents contributeurs sont confrontées par algorithmes, et permettent ainsi une identification unique des identités et l’attribution du numéro.

En novembre 2011, la base de données ISNI s’est constituée à partir des données de VIAF (Fichier d’autorité international virtuel), utilisées comme socle, et auxquelles ont été confrontées les données des autres contributeurs. Des mises à jour régulières et réciproques ont lieu entre les bases ISNI et VIAF ; des liens actifs et publics sont faits entre les deux jeux de données.

### La base de données internationale ISNI
Depuis novembre 2011, la base ISNI est accessible en ligne gratuitement. On peut y consulter les identifiants et les métadonnées publiques qui leur sont associées.

La base ISNI permet l’accès à toutes les informations publiques fournies par les contributeurs, et comprend des liens vers d’autres bases de données. Néanmoins, elle n’est pas destinée à rassembler de manière exhaustive des informations sur les entités identifiées.

En plus de l’affichage public, les données peuvent être consultées en MARC 21 et dans un format spécifique de production (le format pica). Elles peuvent être récupérées en format XML via le protocole SRU. Une récupération en RDF est également prévue.

## Documentation

[Aide pour la recherche dans la base ISNI] (http://isni.oclc.nl:8080/isni/psi_help/?DB=1.2&LNG=EN&COOKIE=U51,KENDUSER,I28,B0028++++++,SY,NISNI,D1.2,E9e8ae8d3-20,A,H1,,3-28,,30-41,,43-59,,65-70,,74-75,R194.199.4.203,FY&MENUIKT=8006,1003,1016,3003,3004,3005,3006,7001,7002,3000,2004,4,3018,1018,21,63,6105,6106,6107,7,8,12,6102,7060,6277,54,6281,6282,55,31,6280,6200,6201,6210,6211,6212,6213,6214,6215,1007,2009,6141,1019,6129,6130,6122,6123,6124,8065,6127,6125)

## Exemples