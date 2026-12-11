
<div align="center">

# ⚖️ SGDJ

### Système de Gestion des Dossiers Judiciaires

**Application web sécurisée · Stage PFA · Présidence du Ministère Public (Maroc) · Juillet 2026**

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens)
<br>
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp)

</div>

---

> [!NOTE]
> Le code source de ce projet institutionnel reste confidentiel. Ce dépôt constitue une présentation technique destinée à mon portfolio professionnel.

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
<b>Sécurité web</b><br>
<sub>Mesures inspirées des recommandations OWASP</sub>
</td>
</tr>
</table>

## 📸 Aperçu de l'application

<div align="center">

<img src="images/login.png" width="49%" alt="Authentification">
<img src="images/dashboard.png" width="49%" alt="Tableau de bord">

<br>

**Page de connexion · Tableau de bord**

<br><br>

<img src="images/dossiers.png" width="49%" alt="Dossiers judiciaires">
<img src="images/utilisateurs.png" width="49%" alt="Utilisateurs">

<br>

**Gestion des dossiers · Administration des utilisateurs**

</div>

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Frontend["Frontend - React et Vite"]
        UI["Interface utilisateur"]
        AX["Axios"]
        UI --> AX
    end

    subgraph Backend["Backend - Spring Boot"]
        SEC["Spring Security"]
        CTRL["Controllers REST"]
        SERV["Services métier"]
        REP["Repositories JPA"]
        SEC --> CTRL --> SERV --> REP
    end

    AX -->|"API REST / JWT"| SEC
    REP --> DB[("MySQL")]
    SERV --> MAIL["Service de messagerie"]
```

L'application utilise une architecture en couches qui distingue la présentation, les traitements métier et la persistance des données.

## 📦 Fonctionnalités

| Module | Description |
|---|---|
| 🔐 Authentification | Connexion et récupération du mot de passe |
| 📁 Dossiers judiciaires | Gestion, recherche, archivage et export PDF |
| 📎 Documents | Gestion des pièces jointes selon les autorisations |
| 👥 Utilisateurs | Administration et gestion des comptes |
| 👤 Profil | Modification des informations personnelles |
| 📊 Dashboard | Indicateurs adaptés aux rôles utilisateurs |

## 🛡️ Sécurité de l'application

### Protection des comptes

```mermaid
flowchart LR
    A["Tentatives échouées"] --> B["Restriction temporaire"]
    B --> C["Verrouillage du compte"]
    C --> D["Procédure de réactivation"]
```

<div align="center">

<img src="images/verrouillage.png" width="60%" alt="Protection des comptes">

<br>

<sub>Illustration du mécanisme de verrouillage</sub>

</div>

### Mesures de sécurité

| Domaine | Protection |
|---|---|
| Mots de passe | Hachage BCrypt |
| Authentification | Jetons JWT |
| Autorisations | Contrôle d'accès RBAC |
| Tentatives abusives | Blocage progressif |
| Données entrantes | Validation côté serveur |
| Base de données | Utilisation de JPA |
| Erreurs | Traitement centralisé |
| Communications | Configuration CORS |
| Documents | Contrôle des fichiers et des permissions |

## 🧪 Tests et validation

### Tests fonctionnels

- Vérification des connexions.
- Validation des opérations sur les dossiers.
- Vérification des permissions.
- Contrôle des fonctionnalités d'administration.

### Outils de sécurité

| Outil | Utilisation |
|---|---|
| Postman | Vérification des API REST |
| JUnit | Tests automatisés |
| SQLMap | Recherche de vulnérabilités SQL |
| Burp Suite | Analyse des requêtes HTTP |
| OWASP ZAP | Analyse de sécurité web |

<div align="center">

<img src="images/sqlmap.png" width="49%" alt="Analyse SQLMap">
<img src="images/owasp-zap.png" width="49%" alt="Analyse OWASP ZAP">

<br>

<sub>SQLMap · OWASP ZAP</sub>

</div>

## 🧰 Stack technique

| Couche | Technologies |
|---|---|
| Backend | Java 17, Spring Boot, Spring Security, Spring Data JPA, Hibernate, JWT, BCrypt, Maven |
| Frontend | React, Vite, React Router, Axios |
| Base de données | MySQL |
| Tests | JUnit, Postman, Burp Suite, OWASP ZAP, SQLMap |
| Versioning | Git, GitHub |
| Méthodologie | Agile Scrum |

## 🎓 Contexte professionnel

| Information | Description |
|---|---|
| Organisme | Présidence du Ministère Public |
| Type | Stage PFA |
| Période | Juillet 2026 |
| Pays | Maroc |
| Domaine | Développement Full Stack |

## 📚 Domaines techniques abordés

- Développement d'applications web Full Stack.
- Architecture logicielle et API REST.
- Gestion des bases de données relationnelles.
- Sécurité des applications web.
- Authentification et contrôle des accès.
- Tests fonctionnels et tests de sécurité.
- Gestion de versions avec Git.
- Respect des exigences de confidentialité.

---

## 📬 Contact

<div align="center">

### Ahmed Ousguine

**Étudiant ingénieur en informatique et Réseaux — EMSI**

📧 **Email :** [ousguineahmed@gmail.com](mailto:ousguineahmed@gmail.com)

[![GitHub](https://img.shields.io/badge/GitHub-ahmedou212-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedou212)
[![Email](https://img.shields.io/badge/Gmail-Contact_me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ousguineahmed@gmail.com)

</div>
