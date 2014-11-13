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
  * Commentaire destiné au publique qui apparaît sur la fiche du journal.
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
