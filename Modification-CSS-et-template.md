Pour modifier des éléments d'affichages : 

## Interface générale

Pour toutes les pages de Perunil le template principale est : `perunil/protected/views/layouts/main_btp3.php`

On y trouve les entêtes, le menu et les déclaration de CSS et Javascript. Perunil utilise [Bootstrap](http://getbootstrap.com/) pour l'affichage.

Pour les pages standards, le layout secondaire est : `perunil/protected/views/layouts/column1.php`. Celui-ci permet l'affichage des messages flash.

Pour les pages de gestion des listes, le layout est : `perunil/protected/views/layouts/column2.php`. On y trouve défini le menu des listes.

Pour les modification des différents affichage, il faut retrouvé la page dans le dossier `perunil/protected/views/`.

La marche à suivre est la suivante : 

1. A partir de l'URL, retrouver le controller et l'action appelée.
2. Dans le code, trouver l'instruction `$this->render("XXXX")`. 
3. Si le controller s'appelle par exemple `SiteController`, l'affichage se situe dans le fichier `perunil/protected/views/site/XXXX.php`