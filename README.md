# Smart Home - Conteneurisation Spring Angular

Application web full-stack pour la gestion d'appareils intelligents dans une maison connectée, conteneurisée avec Docker et Docker Compose.

## Technologies

- **Backend**: Spring Boot 3.1.5, Java 17, Maven, JPA/Hibernate, MySQL
- **Frontend**: Angular 14, TypeScript, PrimeNG, TailwindCSS
- **Base de données**: MySQL 8
- **Conteneurisation**: Docker, Docker Compose
- **Outils**: phpMyAdmin

## Fonctionnalités

- Gestion des appareils intelligents (CRUD)
- Gestion des catégories d'appareils
- Interface utilisateur moderne avec PrimeNG
- API REST pour le backend
- Architecture microservices conteneurisée

## Installation

### Prérequis

- Docker
- Docker Compose

### Démarrage

1. Cloner le dépôt
2. À la racine du projet, exécuter :
   ```bash
   docker-compose up -d
   ```

Cette commande démarre tous les services :
- MySQL (port 3306)
- Backend Spring Boot (port 8085)
- Frontend Angular avec Nginx (port 80)
- phpMyAdmin (port 8081)

### Accès

- **Frontend**: http://localhost
- **Backend API**: http://localhost:8085/api
- **phpMyAdmin**: http://localhost:8081

## Structure du projet

```
.
├── Smart_Home_back/          # Backend Spring Boot
│   ├── Dockerfile            # Build multi-stage
│   └── src/
├── smartHome-front/          # Frontend Angular
│   ├── Dockerfile            # Build multi-stage avec Nginx
│   └── src/
└── docker-compose.yml        # Configuration des services
```

## Build

Les Dockerfiles utilisent un build multi-stage :
- **Backend**: Compilation Maven puis image runtime Java
- **Frontend**: Build Angular puis image Nginx pour servir les fichiers statiques
