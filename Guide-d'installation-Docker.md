| [ ⬅️ Retour à l'accueil ](Accueil) |
| -- |

# Guide d'installation - Docker

> Attention, ce tutoriel ne couvrira pas tous les détails concernant _Docker_. Si vous voulez en savoir plus, veuillez consulter la [documentation officielle](https://docs.docker.com/)

## Intro - Description des fichiers Docker

Le serveur de **Buried Sky** fonctionne avec deux services obligatoires, plus un service optionnel : 

- **Le service _server_** : Ce service contient l'ensemble du _code source_, ainsi que l'exécutable _npm_ pour **NodeJS**, et les _dépendances_ du projet.
- **Le service _database_** : Ce service contient la base de données **MySQL**.
- **Le service _phpmyadmin_** : Ce service (_optionnel_) contient un serveur web contenant une instance de PHPMyAdmin prête à l'emploi. Il ne sert qu'a avoir une interface web permettant de manipuler la base de données.

Ces trois services sont définis dans le fichier `docker-compose.yml` contenu à la racine du projet.

Les services **_database_** ainsi que **_phpmyadmin_** peuvent être configurés directement via le fichier `docker-compose.yml` si besoin, notamment pour changer les identifiants de connexion à la base de données.

Le service **_server_** quant à lui, est défini dans le fichier `Dockerfile`, lui aussi présent à la racine du projet.

## Étape 1 - Récupération du projet.

Pour pouvoir installer le serveur de **Buried Sky**, il vous faudra installer sur votre machine deux outils : 
- [Docker](https://docs.docker.com/engine/installation/)
- [Git](https://git-scm.com/downloads)

Les liens ci-dessus vous guideront vers les guides d'installation respectifs de ces deux outils.

Une fois ces deux outils installés, vous pouvez récupérer le code source du serveur. Pour cela, suivez les étapes suivantes : 
1. **Créez un dossier** sur votre machine, puis **accédez-y** via un terminal. _Ce dossier contiendra le dossier du projet._
2. **Clonez le dépôt Git** via la commande `git clone https://github.com/Argann/Buried-Sky-Server.git`
3. **Déplacez-vous** dans le dossier ainsi créé.

Vous avez maintenant accès sur votre machine à l'ensemble de fichiers sources du projet.

## Étape 2 - Lancement du serveur

Pour pouvoir lancer dès à présent le serveur, vous n'avez qu'une commande à taper : 

`docker-compose up --build`

Normalement, chaque service devrait s'initialiser, puis se lancer.

Si vous n'avez pas changer les ports par défaut, vous devriez pouvoir accéder à l'interface PHPMyAdmin via l'url `http://localhost:8080`. Les identifiants sont ceux que vous avez définis dans le fichier `docker-compose.yml`, dans le service _database_. Pour le nom du serveur, il suffit de taper `database`.

## Étape 3 - Arrêt du serveur

L'arrêt du serveur fonctionne grâce à un simple `ctrl+c`.

Si vous avez lancé le serveur en mode détaché (c-à-d en utilisant l'option `-d`), vous pouvez l'arrêter en tapant `docker-compose stop`.

> **Attention, la suppression des containers ou des images liées au service _database_ peut entraîner la perte des données contenues dans la base de données. Veuillez faire des mises à jour régulières.**