
<div align="center">

# ⚖️ SGDJ

### Système de Gestion des Dossiers Judiciaires

Application web sécurisée — Stage PFA 2026

Présidence du Ministère Public — Maroc

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-green)
![React](https://img.shields.io/badge/React-blue)
![MySQL](https://img.shields.io/badge/MySQL-4479A1)
![Security](https://img.shields.io/badge/Spring_Security-green)
![JWT](https://img.shields.io/badge/JWT-black)

</div>

---

## 📖 Présentation

SGDJ est une application web de gestion des dossiers judiciaires, réalisée en binôme dans le cadre d'un stage PFA effectué en juillet et août 2026.

Le projet vise à centraliser la gestion des dossiers, des documents et des utilisateurs dans un environnement sécurisé.

> Ce dépôt présente le projet à des fins de portfolio. Le code source institutionnel reste privé.

## 🚀 Fonctionnalités principales

- Authentification sécurisée.
- Gestion des dossiers judiciaires.
- Gestion des documents et pièces jointes.
- Administration des utilisateurs.
- Gestion des rôles et des permissions.
- Tableaux de bord.
- Recherche, filtrage et archivage.
- Gestion des profils utilisateurs.

## 🏗️ Architecture

```mermaid
flowchart TD
    A[Frontend - React] --> B[API REST]
    B --> C[Spring Security]
    C --> D[Controllers]
    D --> E[Services]
    E --> F[Repositories JPA]
    F --> G[(MySQL)]
```

## 🛠️ Technologies utilisées

| Domaine | Technologies |
|---|---|
| Backend | Java 17, Spring Boot |
| Frontend | React, Vite, Axios |
| Base de données | MySQL |
| Persistance | JPA, Hibernate |
| Sécurité | Spring Security, JWT, BCrypt |
| Tests | JUnit, Postman |
| Versioning | Git, GitHub |
| Méthodologie | Agile Scrum |

## 🔐 Sécurité

Le projet intègre plusieurs mécanismes de protection :

- Authentification par JWT.
- Contrôle des accès selon les rôles.
- Hachage des mots de passe.
- Protection contre les tentatives de connexion abusives.
- Validation des données.
- Gestion des erreurs.

## 📸 Aperçu de l'application

Les captures de démonstration autorisées seront ajoutées dans cette section.

## 🎓 Contexte professionnel

- Type : Stage PFA.
- Organisme : Présidence du Ministère Public.
- Période : Juillet – Août 2026.
- Réalisation : Travail en binôme.

## 👥 Équipe du projet

- Ahmed Ousguine — Étudiant ingénieur à l'EMSI.
- Aicha Chrika — Étudiante ingénieure à l'ENSA Al Hoceima.

---

<div align="center">

Ahmed Ousguine | Computer Engineering Student at EMSI

</div>
