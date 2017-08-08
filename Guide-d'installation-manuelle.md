| [ ⬅️ Retour à l'accueil ](Home) |
| -- |

# Guide d'installation manuelle

Bien que l'utilisation de _Docker_ soit fortement recommandée pour simplifier l'installation du projet, vous pouvez bien sur choisir de ne pas l'utiliser.

## Étape 1 - Installation des pré-requis

Le projet à besoin de quelques pré-requis pour fonctionner : 
- [Git](https://git-scm.com/downloads)
- [NodeJS](https://nodejs.org/en/download/)
- [MySQL](https://dev.mysql.com/downloads/)

Vous pouvez aussi utiliser _MySQL_ via un serveur _WAMP_ (ou _LAMP_, _MAMP_, etc.).

> Étant donné que l'installation de ces composants diffère suivant les système d'exploitation, veuillez vous référer aux guides officiels.

## Étape 2 - Récupération du projet

Une fois Git d'installé, vous pouvez récupérer le code source du serveur. Pour cela, suivez les étapes suivantes : 
1. **Créez un dossier** sur votre machine, puis **accédez-y** via un terminal. _Ce dossier contiendra le dossier du projet._
2. **Clonez le dépôt Git** via la commande `git clone https://github.com/Argann/Buried-Sky-Server.git`
3. **Déplacez-vous** dans le dossier ainsi créé.

Vous avez maintenant accès sur votre machine à l'ensemble de fichiers sources du projet.

## Étape 3 - Configuration du projet

Avant de pouvoir lancer votre projet, il va falloir le configurer.

La première étape est de récupérer les dépendances _NodeJS_ nécessaires pour notre serveur. Cette étape se fait très simplement grâce à la commande : 

`npm install`

> Vous devrez peut-être avoir les droits administrateurs.

Ensuite, il vous faut changer les identifiants de connexion du serveur à la base de données. Ils sont contenus dans le fichier `/config/default.json`, dans la partie `Database`. 

Veuillez les modifier à votre convenance.

## Étape 4 - Lancement du projet

Normalement, vous devriez pouvoir lancer le projet grâce à la commande suivante : 

`node index.js`

> **Attention : chaque installation manuelle différant suivant les utilisateurs, il est difficile de fournir une aide complète pour chaque cas d'utilisation précis. Néanmoins, si vous remarquez une erreur, ou un bug, qui est directement lié au code, n'hésitez pas à ouvrir un ticket de bug**