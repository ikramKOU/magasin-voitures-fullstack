Fullstack Test Project – Magasin de Voitures

Ce projet est une application Full Stack pour la gestion d’un magasin de voitures, où chaque voiture est reliée à un propriétaire.
Le projet utilise :

Backend : Spring Boot (Java)

Frontend : React.js

Base de données : MariaDB

Docker & Docker Compose pour faciliter le déploiement

Prérequis

Avant de lancer le projet, assurez-vous d’avoir installé :

Docker
 et Docker Compose

Java 17
 (pour tester le backend localement si besoin)

Node.js & npm
 (pour tester le frontend localement si besoin)

Installation et lancement
1. Cloner le projet
git clone https://github.com/ikramKOU/magasin-voitures-fullstack.git
cd magasin-voitures-fullstack

2. Lancer les containers Docker

Le projet contient un fichier docker-compose.yml qui va lancer backend, frontend et MariaDB.

docker-compose up -d


Le backend sera disponible sur : http://localhost:8081

Le frontend sera disponible sur : http://localhost:3000

MariaDB sera exposée sur le port : 3306

Pour voir les logs en direct :

docker-compose logs -f


Pour arrêter tous les containers :

docker-compose down

3. Vérifier la base de données

Se connecter à MariaDB :

docker exec -it mariadb mysql -u user -p


Mot de passe : user (ou celui défini dans le docker-compose.yml)

Utiliser la base de données :

USE compagnie;
SHOW TABLES;

4. Tester le backend (API)

Toutes les routes backend utilisent Spring Boot et exposent des endpoints REST.

Exemple : récupérer toutes les voitures

GET http://localhost:8081/voitures


Tu peux tester avec Postman ou un navigateur (GET uniquement).

5. Tester le frontend

Le frontend React est servi par Nginx dans Docker, sur le port 3000

Ouvrir simplement :

http://localhost:3000


Toutes les fonctionnalités sont disponibles depuis l’interface utilisateur :

Ajouter un propriétaire

Ajouter une voiture

Voir les voitures et leurs propriétaires

Notes importantes

Assurez-vous que les ports 8081 et 3000 sont libres sur votre machine. Sinon, modifiez le docker-compose.yml.

La base de données MariaDB est pré-configurée pour créer automatiquement la base compagnie et un utilisateur user.

Ce README est conçu pour que tout le projet puisse être lancé directement via Docker Compose sans configuration supplémentaire.