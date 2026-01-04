# TP25 - Architecture Microservices

Ce projet met en œuvre une architecture microservices utilisant Spring Boot, Spring Cloud, Consul et Docker.

## Description

Le système est composé des services suivants :

*   **Gateway Service** (Port 8888) : Point d'entrée unique pour toutes les requêtes, routage vers les microservices appropriés.
*   **Consul Service** (Port 8500) : Service de découverte et registre de services.
*   **Client Service** (Port 8088) : Microservice gérant les entités "Client".
*   **Voiture Service** (Port 8089) : Microservice gérant les entités "Voiture".
*   **MySQL** (Port 3307) : Base de données partagée pour les services.
*   **PhpMyAdmin** (Port 8081) : Interface d'administration pour la base de données MySQL.

## Screenshots

<!-- Placez vos captures d'écran ici -->

### Vue d'ensemble de l'architecture
![Architecture Diagram](PLACEHOLDER_LINK_1)

### Interface Consul
![Consul Dashboard](PLACEHOLDER_LINK_2)

### Exemple de requête API
![API Request](PLACEHOLDER_LINK_3)

---

## Prérequis

*   Docker
*   Docker Compose

## Comment lancer le projet

1.  Assurez-vous que Docker est en cours d'exécution.
2.  À la racine du projet, exécutez la commande suivante :

```bash
docker-compose up -d --build
```

3.  Vérifiez que tous les conteneurs sont en cours d'exécution via `docker ps`.

## Accès aux services

*   **Consul Dashboard** : [http://localhost:8500](http://localhost:8500)
*   **PhpMyAdmin** : [http://localhost:8081](http://localhost:8081)
*   **Gateway** : [http://localhost:8888](http://localhost:8888)

## Structure du Projet

```
TP25/
├── car/            # Service Voiture
├── client/         # Service Client
├── gateway/        # Service Gateway
└── docker-compose.yml
```
