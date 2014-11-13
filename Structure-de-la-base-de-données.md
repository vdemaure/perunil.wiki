# Schéma de la base de données

![Schéma de la base de données de perunil 2](https://raw.githubusercontent.com/vdemaure/perunil/master/protected/data/schema_perunil2.png)

# Détail des tables et des colonnes
## Table Journal

* perunilid (bigint(20) unsigned, auto_increment) : numéro d'identification unique d'un journal dans Perunil.
* titre(varchar(250))
* soustitre (varchar(250))
* titre_abrege (varchar(100))
* titre_variante (varchar(250))
* faitsuitea (varchar(250))
* devient (varchar(250))
* issn (varchar(120))
* issnl (varchar(9))
* nlmid (varchar(15))
* reroid (varchar(50))
* doi (varchar(250))
* coden (varchar(6))
* urn (varchar(250))
* publiunil (tinyint(1))
* url_rss (varchar(2083))
* commentaire_pub (varchar(500))
* parution_terminee (tinyint(1))
* openaccess (tinyint(1))
* creation (bigint(20))
* modification (bigint(20))
* DEPRECATED_sujetsfm (varchar(1000))
* DEPRECATED_fmid (int(11))
* DEPRECATED_historique (longtext)
