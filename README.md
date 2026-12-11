
<div align="center">

# ⚖️ SGDJ

### Système de Gestion des Dossiers Judiciaires

**Application web sécurisée | Stage PFA 2026**

Présidence du Ministère Public — Maroc

Juillet 2026

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=jsonwebtokens)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

</div>

---

> [!NOTE]
> Ce dépôt présente un projet institutionnel à des fins de portfolio professionnel. Le code source reste privé pour des raisons de confidentialité.

## 📖 Présentation du projet

SGDJ (Système de Gestion des Dossiers Judiciaires) est une application web Full Stack développée dans le cadre d'un stage PFA à la Présidence du Ministère Public au Maroc.

L'objectif du projet est de centraliser et de faciliter la gestion des dossiers judiciaires, des documents et des utilisateurs au sein d'une plateforme sécurisée.

## 🎯 Objectifs

- Digitaliser la gestion des dossiers judiciaires.
- Centraliser les informations et les documents.
- Faciliter la recherche et le suivi des dossiers.
- Gérer les utilisateurs et leurs autorisations.
- Renforcer la sécurité et la confidentialité des données.
- Proposer une interface intuitive et fonctionnelle.

## 🚀 Fonctionnalités principales

| Module | Fonctionnalités |
|---|---|
| Authentification | Connexion sécurisée et gestion des sessions |
| Dossiers judiciaires | Création, consultation et modification |
| Documents | Gestion des documents et pièces jointes |
| Utilisateurs | Administration des comptes utilisateurs |
| Autorisations | Gestion des rôles et permissions |
| Dashboard | Visualisation des informations |
| Recherche | Recherche et filtrage des dossiers |
| Profil | Gestion des informations personnelles |

## 🏗️ Architecture de l'application

```mermaid
flowchart TD
    A["Utilisateur"] --> B["Frontend - React / Vite"]
    B <-->|HTTP / JSON| C["API REST"]
    C --> D["Spring Security / JWT"]
    D --> E["Controllers"]
    E --> F["Services"]
    F --> G["Repositories - JPA / Hibernate"]
    G <--> H[("MySQL")]
```

L'application repose sur une architecture en couches permettant de séparer les interfaces utilisateur, la logique métier et l'accès aux données.

## 🛠️ Stack technique

### Back-end

- Java 17
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- JWT
- Maven

### Front-end

- React
- Vite
- JavaScript
- Axios
- HTML / CSS

### Base de données

- MySQL

### Outils de développement

- IntelliJ IDEA
- Git
- GitHub
- Postman
- JUnit

## 🔐 Sécurité

L'application intègre plusieurs mécanismes de sécurité :

- Authentification basée sur JWT.
- Hachage des mots de passe avec BCrypt.
- Contrôle des accès selon les rôles.
- Protection contre les tentatives de connexion abusives.
- Validation des données.
- Gestion des erreurs.
- Protection des ressources et des documents.

## 📸 Aperçu de l'application

Les captures d'écran de démonstration autorisées seront ajoutées prochainement.

## 🎓 Contexte professionnel

| Information | Description |
|---|---|
| Type de projet | Stage PFA |
| Organisme d'accueil | Présidence du Ministère Public |
| Pays | Maroc |
| Période | Juillet 2026 |
| Domaine | Développement Full Stack |

## 📚 Domaines techniques abordés

- Développement d'applications Full Stack.
- Conception d'API REST.
- Programmation orientée objet.
- Architecture logicielle en couches.
- Gestion des bases de données relationnelles.
- Authentification et autorisation.
- Sécurité des applications web.
- Gestion de versions avec Git.
- Collaboration dans un environnement professionnel.

## 🔒 Confidentialité

Ce repository est exclusivement destiné à la présentation du projet dans un portfolio professionnel.

Le code source institutionnel, les configurations sensibles et les données confidentielles ne sont pas accessibles publiquement.

---

<div align="center">

### Ahmed Ousguine

**Computer Engineering Student at EMSI**

Aspiring Software Engineer

[![GitHub](https://img.shields.io/badge/GitHub-ahmedou212-181717?style=for-the-badge&logo=github)](https://github.com/ahmedou212)

</div>
