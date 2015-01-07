# Pré-requis

* PHP 5.3 (avec extension intl)
* MySQL
* Yii 1.1 (http://www.yiiframework.com/download/)

# Installation des fichiers

1. Télécharger les fichier depuis GitHub (https://github.com/vdemaure/perunil/archive/master.zip)
2. Décompresser les fichiers dans le dossier `./perunil`. 
2. Télécharger Yii 1.1
3. Décompresser Yii 1.1 dans un dossier `./lib`
4. Importer le fichier `./perunil/protected/data/perunil_journal_v2.sql` dans le serveur MySql. Celui-ci va créer la base de donnée appelée _perunil_journals-v2_ avec toutes les tables nécessaires.

Un administrateur est créé par défaut :
login : admin
mot de passe : admin

# Modification des fichiers de configuration
## ./perunil/protected/config/main.php

Modifiez les données d'accès à la base en retrouvant dans le fichier main.php les lignes ci-dessous.
Il faut remplacer les caractères indiqués par '<<<...>>>' par les données correctes. 

        'db' => array(
            'connectionString' => 'mysql:host=localhost;dbname=<<<Nom de la base de données>>>',
            'emulatePrepare' => true,
            'username' => '<<<Nom de l'utilisateur de la base de données>>>',
            'password' => '<<<Mot de passe de la base de données>>>',
            'charset' => 'utf8',

## ./perunil/index.php

Dans ce fichier, il faut modifier le chemin d'accès au framwork Yii, en fonction du numéro de version. Par exemples pour la version 1.1.15.022a51 de Yii, la ligne suivante est appropriée : 

    $yii=dirname(__FILE__).'/../lib/yii-1.1.15.022a51/framework/yii.php';

Si vous déployez Perunil dans un envrionement de production, il faut aussi commenter les deux lignes suivantes : 

    defined('YII_DEBUG') or define('YII_DEBUG',true);
    defined('YII_TRACE_LEVEL') or define('YII_TRACE_LEVEL',3);
