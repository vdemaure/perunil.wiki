Pour réaliser des modifications ou des insertions en masse, il est possible de préparer les données dans un fichier CSV avant de les importer dans Perunil.

Pour obtenir un fichier utilisable par Perunil, il est nécessaire de procéder tout d'abord à une exportation.
## Exporter des donneées au format CSV
1. Effectuer une _recherche admin_
2. Lorsque la liste des résultats s'affiche, cliquez sur le bouton _Exporter en CSV_
3. Ouvrez le fichier ainsi généré dans Excel. Le separteur est un ';', le jeu de caractères est 'UTF-8'.

[[Modifier la liste des champs exporté]]

## Fonctionnement de l'importation
Les entêtes de colonne (ligne 1 dans Excel) sont indispensables pour que Perunil puisse effectuer l'importation. Elles ne doivent en aucun cas être modifiées.

### Modification d'un abonnement existant
Perunil va tout d'abord déterminer si la ligne CSV concerne la modification d'un abonnement existant ou la création d'un nouvel abonnement. Il utilise pour cela le champ `abonnement_id`. Si celui-ci est rempli et valide, l'abonnement ainsi identifié sera modifié. Sinon il s'agit d'un nouvel abonnement.

### Création d'un nouvel abonnement
Si le champ `abonnement_id` n'est pas rempli ou est invalide, Perunil considère qu'il faut créer un nouvel abonnement. Pour déterminer à quel journal le rattacher, les champs suivants sont analysés par ordre de priorité.

1. `perunilid` : si ce champ est valide, le journal correspondant est choisi pour y attacher le nouvel abonnement.
2. `journal-issn`, `journal-issnl` : Si le champ précédent ne contient aucune information valide, Perunil effectue une recherche à partir de l'_issn_ et de l'_issnl_. Il propose à l'utilisateur une liste de journaux correspondant à ces critères de recherche.
3. `journal-titre` : Si aucun des champs précédents ne contient d'informations valides, Perunil effectue une recherche à partir du titre. Il propose à l'utilisateur une liste de journaux correspondant à ce critère de recherche.

L'utilisateur a toujours la possbilitié lors de l'importation d'indiquer manuellement le _perunilid_ ou de créer un nouveau journal.

## Principe de modification du fichier CSV

* Pour appliquer une modification à un abonnement existant, le champ `abonnement_id` doit être rempli et valide.
* Pour créer un nouvel abonnement, le champ `abonnement_id` doit vide.
   * Les champs `perunilid`, `journal-issn`, `journal-issnl` et `journal-titre` peuvent être utilisé pour faciliter l'identification du journal auquel attacher le nouvel abonnement

### Champs appartenant directement un abonnement
Toute modification des champs suivants sera directement appliquée à l'abonnement concerné après validation par l'utilisateur.

* `titreexclu` : Indiquez '1' pour placer le journal en mode titre exclu, sinon '0'.
* `package` : 
* `no_abo` : 
* `url_site` : 	
* `acces_elec_gratuit` : 
* `acces_elec_unil` : 
* `acces_elec_chuv` : 
* `embargo_mois` : 
* `acces_user` : 
* `acces_pwd` : 
* `etatcoll` : 
* `etatcoll_deba` : 
* `etatcoll_debv` : 
* `etatcoll_debf` : 
* `etatcoll_fina` : 
* `etatcoll_finv` : 
* `etatcoll_finf` : 
* `cote` : 
* `reroid` : 
* `reroholdid` : 
* `editeur_code` : 
* `editeur_sujet` : 
* `commentaire_pro` : 
* `commentaire_pub` : 




### Champs concerant les listes liées à l'abonnement
