# Installation de Java :

## Linux (Ubuntu/Debian) :

Installation Oracle JDK

    téléchargez le JDK dans la version souhaitée sur le site de Oracle

    dézippez le JDK dans le répertoire /usr/lib/jvm

    installez dans “update-alternatives” la JRE (java) : sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/[votre_jdk]/jre/bin/java priorité (priorité = un nombre de tri dans la liste des JDK de update-alternatives. Peu important).

    installez dans “update-alternatives” le JDK (javac) : sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/[votre_jdk]/bin/javac priorité (priorité = un nombre de tri dans la liste des JDK de update-alternatives. Peu important).

    sélectionnez le JRE par défaut : sudo update-alternatives --config java (puis sélectionnez le JRE)

    sélectionnez le JDK par défaut : sudo update-alternatives --config javac (puis sélectionnez le JDK)


Vous pourrez switchez entre les différentes versions de Java (et javac) via la commande sudo update-alternatives --config .


Télécharger le JDK :

http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html



## Windows (10) :


# Connexion à la BDD Mysql :

Pour binder le driver de mysql au projet java sur IntelliJ :

Aller dans la classe JDBC, configurer les variables en static avec les données de votre bd.

**File --> Projet Structure... --> Libraries --> + Java --> Choisir le dossier mysql-connector-java-5.1.45 dans le projet --> OK --> OK --> OK**

Exécutez le projet avec, en première ligne de la méthode main de la classe Main :

JDBC.getInstance().getConnection();

Si rien n'apparait dans la console de l'IDE hormis des WARNING c'est bon.

