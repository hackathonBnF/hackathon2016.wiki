# API GALLICA de Recherche CATEGORIES
## Contexte

J'ai effectué une recherche via l'API SRU et je veux pouvoir affiner ma recherche en fonction de critères prédéfinis.
Pour cela le service categories permet d’agréger des informations sur la requête initiale.

Le services s'interroge de la sorte : 

http://gallica.bnf.fr/services/Categories?SRU=

le paramètre SRU est en fait une requête écrite en CQL (cf [API GALLICA DE RECHERCHE SRU](https://github.com/hackathonBnF/hackathon2016/wiki/API-GALLICA-RECHERCHE-SRU) dans la section "Les mots clé implémentés en CQL"

Si ma requête SRU était la suivante : [http://gallica.bnf.fr/SRU?operation=searchRetrieve&version=1.2&query=%28gallica%20all%20%22toto%22%29&suggest=0&startRecord=30](http://gallica.bnf.fr/SRU?operation=searchRetrieve&version=1.2&query=%28gallica%20all%20%22toto%22%29&suggest=0&startRecord=30)

Alors je vais appelé mon service Catgeories de la sorte : 
[http://gallica.bnf.fr/services/Categories?SRU=%28gallica%20all%20%22toto%22%29](http://icgallica.bnf.fr/services/Categories?SRU=%28gallica%20all%20%22toto%22%29)

