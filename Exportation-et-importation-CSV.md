Pour réaliser des modification ou des insertion en masse, il est possible de préparer les données dans un fichier CSV avant de les importer dans Perunil.

Pour obtenir un fichier utilisable par Perunil, il est nécessaire de procéder tout d'abord à une exportation.
## Exporter des donner au format CSV
1. Effectuer une _recherche admin_
2. Lorsque la liste des résultat s'affiche, cliquer sur le bouton _Exporter en CSV_
3. Ouvrez le fichier généré dans Excel. Le separteur est un ';', le jeu de caractères est 'UTF-8'.

[[Modifier la liste des champs exporté]]

## Fonctionnement de l'importation
Les entêtes de colonne (ligne 1 dans Excel) sont indispensables pour que Perunil puisse effectuer l'importation. Ils ne doivent en aucun cas être modifié.

### Modification d'un abonnement existant
Perunil va tout d'abord déterminer si la ligne CSV concerne la modification d'un abonnement existant ou la création d'un nouvel abonnement. Il utilise pour cela le champ `abonnement_id`. Si celui-ci est rempli et valide, l'abonnement ainis identifié sera modifié. Sinon il s'agit d'un nouvel abonnement.

### Création d'un nouvel abonnement
Si le champ `abonnement_id` n'est pas rempli ou est invalide, Perunil considère qu'il faut créer un nouvel abonnement. Pour déterminer à quel journal le rattacher, les champs suivant sont analysé par ordre de priorité.
1. `perunilid` : si ce champ est valide, le journal correspondant est choisi pour y attaché le nouvel abonnement.
2. `journal-issn`, `journal-issnl` : Si le champ précédent ne contient aucune information valide, Perunil effectue une recherche à partir de l'issn et de l'issnl. Il propose à l'utilisateur une liste de journaux correspondant à ces critères de recherche.
3. `journal-titre` : Si aucun des champs précédent ne contient d'information valide, Perunil effectue une recherche à partir du titre. Il propose à l'utilisateur une liste de journaux correspondant à ce critère de recherche.

L'utilisateur a toujours la possbilitié lors de l'importation d'indiquer manuellement le _perunilid_ ou de créer un nouveau journal.

### Champs d'identification du journal
Les 5 premier champs sont utilisé par Perunil pour identifier le journal auquel se rattache l'abonnement décrit dans la suite de la ligne CSV.

