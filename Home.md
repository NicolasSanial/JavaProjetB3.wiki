## Installation de Java :

### Linux (Ubuntu/Debian) :


## Connexion à la BDD Mysql :

Pour binder le driver de mysql au projet java sur IntelliJ :

Aller dans la classe JDBC, configurer les variables en static avec les données de votre bd.

**File --> Projet Structure... --> Libraries --> + Java --> Choisir le dossier mysql-connector-java-5.1.45 dans le projet --> OK --> OK --> OK**

Exécutez le projet avec, en première ligne de la méthode main de la classe Main :

JDBC.getInstance().getConnection();

Si rien n'apparait dans la console de l'IDE hormis des WARNING c'est bon.

