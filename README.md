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
<img width="2315" height="828" alt="image" src="https://github.com/user-attachments/assets/2ddc4dce-3c8e-4537-b74c-202eeffc5139" />
<img width="1611" height="910" alt="image" src="https://github.com/user-attachments/assets/f756bd46-0d7a-471b-acc9-c6ef7b4de6bf" />
<img width="2235" height="866" alt="image" src="https://github.com/user-attachments/assets/ea8e5c5b-28ab-4e56-bf57-6086d81e61c0" />



