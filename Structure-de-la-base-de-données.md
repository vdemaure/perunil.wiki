# Schéma de la base de données

![Schéma de la base de données de perunil 2](https://raw.githubusercontent.com/vdemaure/perunil/master/protected/data/schema_perunil2.png)

# Détail des tables et des colonnes
Chaque périodique est représenté de façon abstraite par une entrée de la table _Journal_. Elle contient les données caractérisant de façon unique un périodique, par exemple : les titre, les numéro ISSN et ISSNL, ...

Pour chaque périodique, il peut exister une ou plusieurs entrées dans la table _Abonnement_. On y trouve toutes les information qui caractérise une diffusion du journal sur Internet ou au format papier.

## Table Journal

* perunilid (bigint(20) unsigned, auto_increment)
  * numéro d'identification unique d'un journal dans Perunil.
* titre(varchar(250))
* soustitre (varchar(250))
* titre_abrege (varchar(100))
* titre_variante (varchar(250))
* faitsuitea (varchar(250))
* devient (varchar(250))
* issn (varchar(120))
* issnl (varchar(9))
* nlmid (varchar(15))
* doi (varchar(250))
* coden (varchar(6))
* urn (varchar(250))
* publiunil (tinyint(1))
  * Indique si le journal et une publication de l'Université de Lausanne.
* url_rss (varchar(2083))
* commentaire_pub (varchar(500))
  * Commentaire destiné au public qui apparaît sur la fiche du journal.
* parution_terminee (tinyint(1))
* creation (bigint(20))
  * Lien vers l'entrée de la table modification indiquant la création du journal.
* modification (bigint(20))
  * Lien vers l'entrée de la table modification indiquant la dernière modification d'un champ du journal.
* DEPRECATED_sujetsfm (varchar(1000))
  * Liste des sujets utilisés dans l'ancienne base FileMaker.
* DEPRECATED_fmid (int(11))
  * Numéro d'identification de l'ancienne base FileMaker.
* DEPRECATED_historique (longtext)
  * Historique des modifications enregistré dans la version 1 de Pérunil.

## Table abonnement

* abonnement_id (bigint(20) unsigned,auto_increment)
  * Numéro d'identification unique de l'abonnement.
* titreexclu (tinyint(1))
  * Si vrai, le titre n'est pas visible du public.
* package (varchar(250))
* no_abo (varchar(50))
* url_site (varchar(2083))
* openaccess (tinyint(1))
* acces_elec_gratuit (tinyint(1))
* acces_elec_unil (tinyint(1))
* acces_elec_chuv (tinyint(1))
* embargo_mois (tinyint(4))
* acces_user (varchar(50))
  * Si rempli avec acces_pwd, ces données sont affichée à l'utilisateur UNIL ou CHUV lorsqu'il désire consulter le périodique en ligne.
* acces_pwd (varchar(50))
* commentaire_etatcoll (varchar(500))
* etatcoll (varchar(250))
* etatcoll_deba (mediumint(9))
* etatcoll_debv (mediumint(9))
* etatcoll_debf (mediumint(9))
* etatcoll_fina (mediumint(9))
* etatcoll_finv (mediumint(9))
* etatcoll_finf (mediumint(9))
* reroid (varchar(50))
  * Ce champ est utilisé pour créer un lien vers le catalogue Rero pour les périodique papier.
* reroholdid (varchar(20)),
* cote (varchar(250))
* editeur_code (varchar(100))
* editeur_sujet (varchar(250))
* commentaire_pro (varchar(500))
  * Commentaire visible seulement aux administrateurs.
* commentaire_pub (varchar(500))
  * Commentaire destiné au public qui apparaît sur la fiche de l'abonnement.
* perunilid (bigint(20) unsigned)
  * Lien de l'abonnement vers la fiche du journal. Ne peut être NULL. Peut-être modifier pour attacher l'abonnement à un autre journal.
* perunilid_old (bigint(20) unsigned)
  * Numéro d'identification unique correspondant dans la base Perunil 1. Permet de créer un lien vers la base perunil 1 pour les abonnement issus de la migration vers la nouvelle version.
* plateforme (smallint(6))
* editeur (smallint(6))
* histabo (smallint(6))
* statutabo (smallint(6))
* localisation (smallint(6))
* gestion (smallint(6))
* format (smallint(6))
* support (smallint(6))
* licence (smallint(6))
* creation (bigint(20))
  * Lien vers l'entrée de la table modification indiquant la création de l'abonnement.
* modification (bigint(20))
  * Lien vers l'entrée de la table modification indiquant la dernière modification d'un champ de l'abonnement.

## Table Modifications

* id (bigint(20)) AUTO_INCREMENT
  * Numéro d'identification unique de la modification, utilisée dans les champs 'création' et 'modification' des tables 'journal' et 'abonnement'.
* old_value (text)
  * Ancienne valeur du champ, remplie seulement en cas de modification.
* new_value (text)
  * Nouvelle valeur du champ.
* action (varchar(255))
  * type de modification soit une des valeurs suivante : 'Création', 'Modification', 'Suppression', 'Nouvelle valeur'.
* model (varchar(255))
  * Nom de la table modifiée.
* field (varchar(255))
  * Nom de la colonne modifiée.
* stamp (datetime)
  * Date et heure de la modification selon le format : aaaa-mm-jj hh:mm:ss
* user_id (varchar(255))
  * id de la table utilisateur.
* model_id (varchar(255))
  * id de la table modifiée. Ex. perunilid, abonnement_id, etc.