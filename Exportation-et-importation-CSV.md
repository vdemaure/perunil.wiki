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

* `titreexclu` : Indiquez '1' pour placer l'abonnement en mode titre exclu, sinon '0'.
* `package` : Une chaîne de caractère.
* `no_abo` : Une chaîne de caractère.
* `url_site` : 	Une chaîne de caractère correspondant à un URL.
* `acces_elec_gratuit` : Indiquez '1' pour signaler un accès gratuit, sinon '0'.
* `acces_elec_unil` : Indiquez '1' pour signaler un accès possible depuis le réseau de l'UNIL, sinon '0'.
* `acces_elec_chuv` : Indiquez '1' pour signaler un accès possible depuis le réseau du CHUV, sinon '0'.
* `embargo_mois` : Nombre entier.
* `acces_user` : Une chaîne de caractère.
* `acces_pwd` : Une chaîne de caractère.
* `etatcoll` : Une chaîne de caractère.
* `etatcoll_deba` : Nombre entier indiquant l'année de début.
* `etatcoll_debv` : Nombre entier indiquant le numéro de volume de début.
* `etatcoll_debf` : Nombre entier indiquant le numéro de fasicule de début.
* `etatcoll_fina` : Nombre entier indiquant l'année de fin.
* `etatcoll_finv` : Nombre entier indiquant le numéro de volume de fin.
* `etatcoll_finf` : Nombre entier indiquant le numéro de fasicule de fin.
* `cote` : Une chaîne de caractère.
* `reroid` : Une chaîne de caractère.
* `reroholdid` : Une chaîne de caractère.
* `editeur_code` : Une chaîne de caractère.
* `editeur_sujet` : Une chaîne de caractère.
* `commentaire_pro` : Une chaîne de caractère, visible seulement des personnes connectée.
* `commentaire_pub` : Une chaîne de caractère, visible par tous les utilisateurs.

### Champs concerant les listes liées à l'abonnement
Les listes liée à l'abonnement comportent toujours deux éléments : le id de la table et le nom lié à cet id. Par exemple, pour le table _localisation_: 

* `localisation` : 27
* `Nom-localisation` : BCUR dépôt légal p3

Pour l'importation seul compte le id (le chiffre). La valeur sous `Nom-xxx` n'est là qu'à titre informatif.

Pour modifier un de ces champs il faut : 

* Cherche dans: _perunil > admin > [gérer les listes](http://www2.unil.ch/perunil/pu2/index.php/smalllist)_, le id de la valeur que l'on souhaite associer à la table abonnement
* On peut aussi créer une nouvelle entrée depuis _perunil > admin > [gérer les listes](http://www2.unil.ch/perunil/pu2/index.php/smalllist)_. Il faut ensuite noter le id de la nouvelle valeur.
* Finalement, modifiez le fichier CSV en insérant l'id dans le champ correspondant.

Lors de l'improtation, seul les id correspondant à une valeur existante de la table indiquée en entête de colonne seront prises en compte.

## Importer un fichier CSV

### Etape 1. Choisir le fichier
1. Depuis le menu _admin_, choisissez _Importation par lot (CSV)_.
2. Sélectionnez le fichier CSV en cliquant sur le bouton _Choisir..._
3. Si nécessaire spécifiez un caractère séparant les champs CSV autre que le ';'.
4. Cliquez sur _Téléverser le fichier_

### Etape 2. Résultat de la lecture du fichier

Si la lecture du fichier est réussie, Pérunil présent un résumé comme dans l'exemple ci-dessous : 

    Nombre de ligne(s) dans le fichier : 15
    Nombre de ligne(s) valide(s) : 15, dont :
        8 abonnement(s) existant(s) à mettre à jour.
        1 abonnement(s) à créer, dont le journal est déjà identifié par le perunilid.
        5 abonnement(s) à créer, dont le journal doit être sélectionné dans une liste.
        1 abonnement(s) à créer, dont le journal doit être crée ou précisé par perunilid.
    Nombre de ligne(s) rejetée(s) : 0

Explication de ce résumé : 

* ` Nombre de ligne(s) dans le fichier` : Il s'agit du nombre de lignes total dans le fichier CSV, sans tenir compte de la ligne d'entête.
* `Nombre de ligne(s) valide(s)` : Les lignes valides contiennent des informations utilisables par Perunil pour mettre à jour la table abonnement.
* `abonnement(s) existant(s) à mettre à jour` : Nombre d'abonnements dont le champs `abonnement_id` était valide. Aucune question ne sera posée à l'utilisateur hormis la validation finale.
* `abonnement(s) à créer, dont le journal est déjà identifié par le perunilid` : Le journal étant identifié, le nouvel abonnement lui sera attaché.  Aucune question ne sera posée à l'utilisateur hormis la validation finale.
* `abonnement(s) à créer, dont le journal doit être sélectionné dans une liste` : Le critère de recherche du journal ne permet pas une identification certaine. L'utilisateur devra choisir parmis une liste de résultats possibles.
* `abonnement(s) à créer, dont le journal doit être crée ou précisé par perunilid` : Aucun critère de recherche n'est disponible pour le journal. L'utilisateur doit effectuer une recherche préalable et entrer le perunilid du journal auquel attacher le nouvel abonnement.

### Etape 3 (optionelle) : sélection du journal

Cette étape n'a lieu que si il y a un nouvel abonnement à créer et que le journal n'a pas pu être identifié de façon certaine.

L'interface propose quatre options : 

1. Sélection du journal dans une liste, issue du critère de recherche le plus précis, soit l'ISSN, soit le titre.
2. Indication du perunilid. Si le journal aquel vous souhaitez joindre ne nouvel abonnement n'apparaît pas, vous devez effectuer une recherche préalable et entrer le perunilid du journal ici.
3. Ne pas traiter cette ligne. 
4. Créer un nouveau journal. Un formulaire permet de créer un journal depuis l'interface d'importation CSV. Seul les champs indispensable peuvent être remplis ici. Vous pourrez effectuer ultérieurement un édition complète du nouveau journal. L'abonnement sera automatiquement attaché à ce nouveau journal.

### Etape 4 : Récapitulatif

Pour chaque abonnement à modifier, vous pouvez vérifer les changements avant que ceux-ci soient appliqués. 

* Dans le cas d'une modification, l'ancienne valeur est affichée en orange, la nouvelle en bleu.
* Dans le cas d'une création, les nouvelles valeurs sont affichées en vert. 

Si cela vous convient, cliquer sur _Executer cette imporation_.
