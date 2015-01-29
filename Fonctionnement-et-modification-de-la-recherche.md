## Introduction

Le code de la recherche est réparé en trois parties : 

2. Le traitement des requêtes utilisateur et la gestion des affichages dans `perunil2/protected/controllers`
1. L'affichage du formulaire et des résultats dans `perunil2/protected/view`.
3. La construction de la requête dans `perunil2/protected/components/SearchComponent`.

Une instance du `SearchComponent` est placé comme variable de session pour conserver les état de la recherche entre les changement de page.

## Recherche simple

La recherche simple est construite de la façon suivante : 

1. Affichage du formulaire 
   * [`perunil2/protected/controllers/SiteController.php`](https://github.com/vdemaure/perunil/blob/master/protected/controllers/SiteController.php) -> actionSimplesearch`
   * [`perunil/protected/views/site/simpleSearch.php`](https://github.com/vdemaure/perunil/blob/master/protected/views/site/simpleSearch.php)
2. Traitement de la requête utilisateur
   * [`perunil/protected/controllers/SiteController.php`](https://github.com/vdemaure/perunil/blob/master/protected/controllers/SiteController.php) -> actionSimpleSearchResults` : récupération de donnée de $_GET, création d'une instance du SearchComponent.
   * [`perunil/protected/components/SearchComponent.php`](https://github.com/vdemaure/perunil/blob/master/protected/components/SearchComponent.php) : Les informations fournies par l'utilisateur sont stockées dans l'instance du SearchComponent. Au moment où les résultat de la recherche sont demandés, une instance de SimpleSearchComponent est crée pour obtenir la requête SQL. Selon le type d'affichage, le SearchComponent fourni un CArrayDataProvider basé sur les journaux ou un CActiveDataProvider basé sur les abonnements.
   * [`perunil/protected/components/SimpleSearchComponent.php`](https://github.com/vdemaure/perunil/blob/master/protected/components/SimpleSearchComponent.php) : Pour chaque type de recherche simple, il existe une fonction spécifique. La fonction construit la requête et la renvoie au SearchComponent.
3. Affichage des résultats. Cette vue est utilise pour l'affichage des résultat de toutes les fonctions de recherche. Si l'utilisateur est connecté, les outils d'administration sont affichés.
   * [`perunil/protected/views/site/searchResults.php`](https://github.com/vdemaure/perunil/blob/master/protected/views/site/searchResults.php)

## Recherche avancée

La recherche avancée est basée sur le même principe que la recherche simple a toutfois deux différences : 
1. Le formulaire de la recherche avancée : [`perunil/protected/views/site/advSearch.php`](https://github.com/vdemaure/perunil/blob/master/protected/views/site/advSearch.php)
2. Les fonctions utilisées pour la génération des requêtes de la recherche avancée est directement dans le  : [`perunil/protected/components/SearchComponent.php`](https://github.com/vdemaure/perunil/blob/master/protected/components/SearchComponent.php)


## Recherche admin

La recherche admin n'est accessible que pour les personnes connectée.

1. Le formulaire de la recherche admin : [`perunil/protected/views/admin/search2.php`](https://github.com/vdemaure/perunil/blob/master/protected/views/admin/search2.php)
2. La classe utilisée pour la génération des requêtes de la recherche admin : [`perunil/protected/components/AdminSearchComponent.php`](https://github.com/vdemaure/perunil/blob/master/protected/components/AdminSearchComponent.php)
