# restaurant-identity-service

> Microservice d'**identité** de la plateforme HubEats : inscription, connexion, émission de **JWT RS256** et contrôle d'accès par rôles.

![Java](https://img.shields.io/badge/Java-17-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-6DB33F) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791) ![JWT](https://img.shields.io/badge/JWT-RS256-black) ![Docker](https://img.shields.io/badge/Docker-compose-2496ED)

Ce service est extrait du monolithe du projet HubEats (PFA) dans le cadre de la migration vers les microservices. Il possède **sa propre base PostgreSQL** (Database-per-Service) et signe les tokens avec une **clé privée RSA** : les autres services vérifient les tokens avec la seule clé publique, sans appeler ce service.

## Fonctionnalités

- Inscription et connexion avec validation des entrées (`jakarta.validation`)
- Mots de passe hachés avec **BCrypt**
- JWT signés en **RS256** (jjwt 0.12) : clé privée pour signer, clé publique partageable
- Filtre `JwtAuthenticationFilter` + contrôle d'accès par rôles : `CLIENT`, `STAFF`, `ADMIN`…
- Erreurs normalisées (`GlobalExceptionHandler` → `ApiError`)
- Schéma versionné avec **Flyway**, sondes **Actuator** (`/actuator/health`)

## API

| Méthode | Route | Accès | Description |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | public | Crée un compte, renvoie `201` + token |
| `POST` | `/api/v1/auth/login` | public | Authentifie, renvoie le token |
| `GET` | `/api/v1/users/me` | JWT | Profil de l'utilisateur connecté |
| `GET` | `/actuator/health` | public | Santé du service |

## Architecture

```
src/main/java/com/restaurant/identity
├── controller/   AuthController, UserController
├── service/      AuthService, UserService, JwtService
├── config/       SecurityConfig, JwtAuthenticationFilter, JwtKeyConfig
├── repository/   UserRepository
├── dto/          LoginRequest, RegisterRequest, AuthResponse, UserResponse
├── entity/       User, Role
└── exception/    GlobalExceptionHandler, ApiError
src/main/resources/db/migration   V1 (users), V2 (téléphone)
docs/adr/                         décisions d'architecture
```

Décisions documentées :
- [ADR 0001 : Greenfield à partir de la spécification](docs/adr/0001-greenfield-from-spec.md)
- [ADR 0002 : JWT asymétrique RS256](docs/adr/0002-jwt-asymmetric-rs256.md)
- [ADR 0003 : Database-per-Service](<docs/adr/0003 — Database-per-Service.md>)

## Démarrer

Prérequis : Java 17, Docker.

**1. Générer la paire de clés** (la clé privée n'est jamais versionnée, cf. `.gitignore`) :

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out keys/private_key.pem
openssl rsa -in keys/private_key.pem -pubout -out keys/public_key.pem
```

**2a. Tout en Docker** (service + PostgreSQL dédié) :

```bash
docker compose up --build
# API sur http://localhost:8081
```

**2b. En local** (PostgreSQL du compose exposé sur le port 5433) :

```bash
docker compose up -d postgres-identity
./mvnw spring-boot:run
```

Variables utiles : `SERVER_PORT` (défaut `8081`), `JWT_PRIVATE_KEY_PATH`, `JWT_PUBLIC_KEY_PATH`.

## Tests

```bash
./mvnw test   # JUnit 5, spring-security-test, Testcontainers (Docker requis)
```

## Stack

Java 17 · Spring Boot 3.4 (Web, Security, Data JPA, Validation, Actuator) · PostgreSQL 16 · Flyway · jjwt · Lombok · Testcontainers · Docker

## Projet lié

[HubEats](https://github.com/omarbahtoure/HubEats) : back-office React/TypeScript de la plateforme. Le plan de migration du monolithe est conservé dans [docs/plan-migration.md](docs/plan-migration.md).

## Auteur

**Oumar Bah Touré**, Software & AI Engineer : [Portfolio](https://bahoumartoure.vercel.app) · [GitHub](https://github.com/omarbahtoure)
