# 🧹 Spring Boot Template — Base prête à l’emploi

Ce repository sert de **template Spring Boot** complet, conçu pour créer rapidement un nouveau projet avec une architecture déjà prête :
**controllers**, **services**, **repositories**, **entities**, **exceptions**, **security**, **mail**, **registre / login**, **confirmation par email**, **CI/CD**, et **Docker**.

L’objectif est de fournir une **base solide et réutilisable**, permettant à n’importe quel futur projet (ou à toi-même dans quelques mois) de gagner du temps en repartant d’une structure propre, fiable, et facilement personnalisable.

---

## 🚀 Fonctionnalités incluses

* Architecture Spring Boot complète
* Système d'authentification (register/login)
* Envoi de mails + confirmation de compte
* Docker + Docker Compose (local & production)
* Pipeline CI/CD GitHub Actions
* Script de déploiement sur serveur distant
* Système de seed admin
* Configuration sécurisée via `.env`

---

# 🔧 1. Checklist de personnalisation obligatoire

Avant de commencer, tu dois **adapter le template à ton nouveau projet**.

### 📦 A. Fichiers et noms du projet

* [ ] Renommer le package principal (`src/main/java/...`)
* [ ] Renommer la classe principale `App`
* [ ] Modifier le `pom.xml` :

    * `artifactId`
    * `name`
    * `description`

### ⚙️ B. Configuration Spring Boot

* [ ] Modifier `application.properties` (nom d'app, mail, DB, etc.)
* [ ] Créer ton fichier `.env` (voir section dédiée ci-dessous)

### 🐳 C. Docker / Déploiement

* [ ] Modifier `docker-compose.yml` (container name – ligne 24)
* [ ] Modifier `deploy/docker-compose.prod.yml` :

    * ligne 31 : adresse du Docker registry
    * ligne 32 : nom du container

### 🔄 D. GitHub Actions (CI/CD)

* [ ] Modifier les tags Docker dans `workflows/ci-cd.yml` (lignes 65 et 66)
* [ ] Ajouter les secrets GitHub **obligatoires** :

| Nom du secret     | Description                |
| ----------------- | -------------------------- |
| `SSH_USER`        | utilisateur SSH du serveur |
| `SSH_PASSWORD`    | mot de passe SSH           |
| `SSH_HOST`        | IP ou domaine du serveur   |
| `DOCKER_USERNAME` | identifiant Docker Hub     |
| `DOCKER_TOKEN`    | token Docker Hub           |

* [ ] Respecter le workflow Git : **feature → dev → main**

### 💻 E. Provider


* [ ] Penser à liberer le port 8080 au niveau de pare-feu

---

# 🗄️ 2. Configurer le fichier `.env`

Créer un fichier `.env` **à la racine du projet**.
Il contient toutes les variables nécessaires pour **Spring**, **Docker** et **la base de données**.

```env
# ----------------------------
# MySQL (Docker)
# ----------------------------
MYSQL_ROOT_PASSWORD=RootStrongPassword
MYSQL_USER=slaveapp
MYSQL_PASSWORD=slavepass
MYSQL_DATABASE=slavery-home-challenge-api

# ----------------------------
# Spring datasource
# ----------------------------
DB_HOST=localhost
DATASOURCE_USERNAME=root
DATASOURCE_PASSWORD=root

# ----------------------------
# Admin seed user
# ----------------------------
ADMIN_USERNAME=admin_username
ADMIN_PASSWORD=admin_password
ADMIN_EMAIL=admin@email.domain

# ----------------------------
# Mail service
# ----------------------------
MAIL_HOST=server.name.domain
MAIL_PORT=SMTP_PORT
MAIL_USERNAME=admin@email.domain
MAIL_PASSWORD=password_app
```

---

# 🧠 TODO – Améliorations à venir

* [ ] Lister **tous** les éléments à renommer pour un changement d’identifiant complet du projet
* [ ] Créer un **script automatique** (bash ou Java) pour renommer :

    * le dossier du projet
    * le package Java
    * la classe main
    * les noms dans le `pom.xml`
* [ ] Ajouter un script qui renomme **le répertoire entier du projet** d’un seul coup
* [ ] Améliorer la documentation pour détailler le fonctionnement du mail + confirmation

---

