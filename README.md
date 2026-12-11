
<div align="center">

# ⚖️ SGDJ

### Système de Gestion des Dossiers Judiciaires

**Application web sécurisée · Stage PFA · Présidence du Ministère Public (Maroc) · Juillet 2026**

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens)

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp)

</div>

---

> [!NOTE]
> Le code source de ce projet institutionnel reste confidentiel. Ce dépôt constitue une présentation technique destinée à mon portfolio professionnel.

## 🎯 Contexte et objectifs

Dans le cadre de la transformation numérique des administrations publiques, le projet SGDJ vise à moderniser la gestion des dossiers judiciaires à travers une application web centralisée et sécurisée.

Le projet répond aux difficultés liées à la gestion traditionnelle des dossiers, à la recherche des informations, à la centralisation des documents et à la protection des données sensibles.

### Objectifs principaux

- Digitaliser la gestion des dossiers judiciaires.
- Centraliser les informations et les documents.
- Faciliter la recherche et le suivi des dossiers.
- Différencier les accès selon les rôles des utilisateurs.
- Intégrer la sécurité dès la conception (Security by Design).
- Évaluer les mécanismes de sécurité par des tests fonctionnels et des tests d'intrusion.

## ✨ En bref

<table>
<tr>
<td align="center" width="25%">
<h3>🔐</h3>
<b>Authentification JWT</b><br>
<sub>Gestion sécurisée des connexions</sub>
</td>
<td align="center" width="25%">
<h3>🛡️</h3>
<b>Protection anti-force brute</b><br>
<sub>Verrouillage progressif des comptes</sub>
</td>
<td align="center" width="25%">
<h3>👥</h3>
<b>RBAC</b><br>
<sub>Gestion des droits par rôle</sub>
</td>
<td align="center" width="25%">
<h3>✅</h3>
<b>Security by Design</b><br>
<sub>Mesures inspirées des recommandations OWASP</sub>
</td>
</tr>
</table>

## 📸 Aperçu de l'application

<div align="center">

<img src="login.png" width="49%" alt="Authentification">
<img src="dashboard.png" width="49%" alt="Tableau de bord">

<br>

**Page de connexion · Tableau de bord**

<br><br>

<img src="dossiers.png" width="49%" alt="Dossiers judiciaires">
<img src="utilisateurs.png" width="49%" alt="Utilisateurs">

<br>

**Gestion des dossiers · Administration des utilisateurs**

</div>

## 🏗️ Architecture de l'application

L'application repose sur une architecture client-serveur et une organisation en couches permettant de séparer la présentation, les traitements métier et la persistance des données.

```mermaid
flowchart LR
    subgraph Frontend["Frontend - React et Vite"]
        UI["Interface utilisateur"]
        AX["Axios"]
        UI --> AX
    end

    subgraph Backend["Backend - Spring Boot"]
        SEC["Spring Security / JWT"]
        CTRL["Controllers REST"]
        SERV["Services métier"]
        REP["Repositories JPA"]
        DTO["DTO / Mappers"]
        SEC --> CTRL --> SERV --> REP
        CTRL --- DTO
    end

    AX -->|"API REST / JSON"| SEC
    REP --> DB[("MySQL")]
    SERV --> MAIL["Service de messagerie"]
    SERV --> PDF["Génération PDF"]
    SERV --> FILES["Stockage des documents"]
```

### Organisation du backend

| Couche | Responsabilité |
|---|---|
| Controllers | Gestion des requêtes HTTP et des réponses REST |
| Services | Traitement de la logique métier |
| Repositories | Accès aux données avec Spring Data JPA |
| Entities | Modélisation des données |
| DTO | Transfert structuré des données |
| Mappers | Transformation entre entités et DTO |
| Security | Authentification et contrôle des autorisations |
| Exceptions | Gestion centralisée des erreurs |
| Configuration | Configuration technique de l'application |

### Organisation du frontend

- Interfaces développées avec React.
- Navigation avec React Router.
- Communication avec le backend via Axios.
- Gestion de l'état d'authentification.
- Protection des routes selon les autorisations.
- Composants réutilisables.
- Notifications et messages de confirmation.
- Pagination et formulaires de gestion.

## 📦 Fonctionnalités principales

| Module | Fonctionnalités |
|---|---|
| 🔐 Authentification | Connexion, déconnexion et authentification JWT |
| 🔑 Gestion des mots de passe | Modification et réinitialisation par e-mail |
| 📁 Dossiers judiciaires | Création, consultation, modification et suppression selon les autorisations |
| 🔍 Recherche | Recherche multicritère, filtrage par statut et pagination |
| 🗃️ Archivage | Archivage des dossiers selon les droits accordés |
| 📄 Export PDF | Génération de documents PDF |
| 📎 Documents | Ajout, téléchargement et suppression des pièces jointes |
| 👥 Utilisateurs | Administration des comptes et gestion des rôles |
| 👤 Profil | Consultation et modification des informations personnelles |
| 📊 Dashboard | Indicateurs et suivi des dossiers |
| 📧 Messagerie | Notifications liées à la sécurité des comptes |
| 🔓 Réactivation | Procédure de déverrouillage des comptes |

## 🗄️ Gestion des données

La persistance des données est assurée par MySQL, Spring Data JPA et Hibernate.

Les principales entités métier sont :

- Utilisateur.
- Dossier judiciaire.
- Document.

L'utilisation des repositories facilite la séparation entre la logique métier et les opérations d'accès à la base de données.

Les DTO permettent de structurer les données échangées entre le frontend et le backend.

## 🛡️ Sécurité de l'application

La sécurité constitue un élément central du projet en raison de la nature sensible des informations manipulées.

L'approche adoptée s'appuie sur les principes de Security by Design ainsi que sur les recommandations OWASP Top 10 et OWASP ASVS.

### Protection des comptes

```mermaid
flowchart LR
    A["Tentatives échouées"] --> B["Restriction temporaire"]
    B --> C["Verrouillage du compte"]
    C --> D["Procédure de réactivation"]
```

<div align="center">

<img src="verrouillage.png" width="60%" alt="Protection des comptes">

<br>

<sub>Illustration du mécanisme de verrouillage</sub>

</div>

### Mesures de sécurité

| Domaine | Protection mise en œuvre |
|---|---|
| Mots de passe | Hachage BCrypt |
| Politique de mot de passe | Validation des critères de sécurité |
| Authentification | JSON Web Tokens (JWT) |
| Autorisations | Role-Based Access Control (RBAC) |
| Tentatives abusives | Blocage progressif |
| Données entrantes | Validation côté serveur |
| Injections SQL | Accès aux données via JPA et requêtes paramétrées |
| Erreurs | Traitement centralisé des exceptions |
| Communications | Configuration CORS |
| Documents | Contrôle des fichiers et des autorisations |
| Routes frontend | Protection des pages nécessitant une authentification |
| Récupération de compte | Procédures de réinitialisation et de réactivation |

## 🧪 Tests et validation

La validation du SGDJ repose sur deux catégories principales de tests : les tests fonctionnels et les tests de sécurité.

### Tests fonctionnels

- Vérification de l'authentification.
- Validation des opérations sur les dossiers.
- Vérification de la recherche et du filtrage.
- Contrôle des autorisations selon les rôles.
- Vérification des fonctionnalités d'administration.
- Vérification de la gestion des utilisateurs.

### Outils de test

| Outil | Utilisation |
|---|---|
| Postman | Vérification des API REST |
| JUnit | Tests automatisés Java |
| SQLMap | Recherche de vulnérabilités d'injection SQL |
| Burp Suite | Interception et analyse des requêtes HTTP |
| OWASP ZAP | Analyse automatisée de sécurité web |

<div align="center">

<img src="sqlmap.png" width="49%" alt="Analyse SQLMap">
<img src="owasp-zap.png" width="49%" alt="Analyse OWASP ZAP">

<br>

<sub>SQLMap · OWASP ZAP</sub>

</div>

## 📊 Résultats des tests

Les résultats documentés dans le rapport de stage permettent d'évaluer le fonctionnement de l'application et l'efficacité des mécanismes de protection intégrés.

| Test | Résultat documenté |
|---|---|
| Authentification valide | Accès autorisé |
| Identifiants incorrects | Connexion refusée |
| Requête sans JWT | Accès refusé |
| JWT invalide | Accès refusé |
| Accès avec un rôle insuffisant | Accès refusé |
| Tests fonctionnels | Principaux scénarios conformes |
| Injection SQL avec SQLMap | Aucune injection exploitable détectée sur le paramètre testé |
| Burp Suite | Rejet des tentatives de modification non autorisée testées |
| OWASP ZAP | Identification de points d'amélioration liés aux en-têtes HTTP |

L'analyse OWASP ZAP réalisée en environnement local n'a pas détecté de vulnérabilité de gravité élevée ou critique lors du scan documenté.

Toutefois, certains points d'amélioration ont été identifiés concernant la configuration des en-têtes de sécurité HTTP.

> [!IMPORTANT]
> Ces résultats concernent les scénarios et l'environnement de test utilisés durant le projet. Ils ne constituent pas une garantie de sécurité absolue ni une certification de l'application.

## 🧰 Stack technique

| Couche | Technologies |
|---|---|
| Langage backend | Java 17 |
| Framework backend | Spring Boot |
| Sécurité | Spring Security, JWT, BCrypt |
| Persistance | Spring Data JPA, Hibernate |
| Frontend | React, Vite, React Router, Axios |
| Base de données | MySQL |
| Validation | Jakarta Bean Validation |
| Génération PDF | OpenPDF |
| Messagerie | Spring Boot Mail |
| Gestion des dépendances | Maven |
| Tests | JUnit, Postman |
| Tests de sécurité | Burp Suite, OWASP ZAP, SQLMap |
| Versioning | Git, GitHub |
| Conception | UML |
| Référentiels de sécurité | OWASP Top 10, OWASP ASVS, OWASP WSTG |

## 📐 Démarche de réalisation

```mermaid
flowchart LR
    A["Analyse des besoins"] --> B["Analyse des risques"]
    B --> C["Conception UML"]
    C --> D["Développement"]
    D --> E["Intégration de la sécurité"]
    E --> F["Tests et validation"]
    F --> G["Analyse des résultats"]
```

La démarche de réalisation couvre les différentes phases du cycle de développement logiciel, depuis l'analyse des besoins jusqu'à l'évaluation de la sécurité.

Une attention particulière a été accordée à l'intégration des exigences de sécurité dès la phase de conception.

## 🎓 Contexte professionnel

| Information | Description |
|---|---|
| Organisme | Présidence du Ministère Public |
| Département | Direction des Systèmes d'Information (DSI) |
| Type | Stage PFA |
| Période | Juillet 2026 |
| Localisation | Rabat, Maroc |
| Domaine | Développement Full Stack et sécurité web |
| Formation | Génie informatique — EMSI |

## 📚 Domaines techniques abordés

- Analyse des besoins fonctionnels et non fonctionnels.
- Conception et modélisation UML.
- Programmation orientée objet.
- Développement backend avec Java et Spring Boot.
- Développement frontend avec React.
- Conception et consommation d'API REST.
- Architecture logicielle en couches.
- Gestion des bases de données relationnelles.
- Authentification et autorisation.
- Développement sécurisé.
- Tests fonctionnels et tests de sécurité.
- Analyse des vulnérabilités web.
- Gestion de versions avec Git.
- Respect des exigences de confidentialité.

## 🚀 Perspectives d'amélioration

Les principales perspectives d'évolution identifiées sont :

- Renforcer la configuration des en-têtes de sécurité HTTP.
- Étendre la couverture des tests automatisés.
- Réaliser des tests de sécurité complémentaires.
- Améliorer les fonctionnalités de recherche.
- Enrichir les mécanismes de suivi des dossiers.
- Développer des fonctionnalités supplémentaires de notification.
- Optimiser l'expérience utilisateur.
- Améliorer progressivement la maintenabilité et la fiabilité du système.

## 🔒 Confidentialité

Ce dépôt est exclusivement destiné à présenter les aspects techniques du projet SGDJ dans le cadre d'un portfolio professionnel.

Le code source institutionnel et les configurations sensibles restent privés.

La présentation publique du projet est soumise au respect des exigences de confidentialité de l'organisme d'accueil.

---


## 📬 Contact

<div align="center">

### Ahmed Ousguine

**Étudiant ingénieur en informatique et Réseaux — EMSI Rabat**

[![GitHub](https://img.shields.io/badge/GitHub-ahmedou212-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedou212)
[![Email](https://img.shields.io/badge/Gmail-Contact_me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ousguineahmed@gmail.com)

</div>



[![GitHub](https://img.shields.io/badge/GitHub-ahmedou212-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedou212)
[![Email](https://img.shields.io/badge/Gmail-Contact_me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ousguineahmed@gmail.com)

</div>
