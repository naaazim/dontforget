# Don't Forget

Plateforme web de gestion de taches personnelle deployee sur [https://dontforget.site](https://dontforget.site).

Projet realise dans le cadre du DevSecOps et MLOps (Ollama / Groq).

---

## Table des matieres

- [Presentation](#presentation)
- [Architecture](#architecture)
- [Stack technique](#stack-technique)
- [Fonctionnalites](#fonctionnalites)
- [MLOps - Assistant IA](#mlops---assistant-ia)
- [DevSecOps](#devsecops)
- [Installation locale](#installation-locale)
- [Deploiement](#deploiement)
- [Auteur](#auteur)

---

## Presentation

Don't Forget est une application full-stack permettant de planifier, organiser et suivre ses taches au quotidien. Elle integre un assistant IA conversationnel capable de creer, lister et decomposer des taches en langage naturel.

---

## Architecture

```
frontend/          React 19 (SPA)
backend/           Spring Boot 3.5 (API REST)
PostgreSQL         Base de donnees relationnelle
Nginx              Reverse proxy + serveur de fichiers statiques
Groq API           Inference LLM (llama-3.3-70b-versatile)
VPS Linux          Hebergement (Debian)
```

```
Client  --->  Nginx (443)  --->  /api/v1/*   --->  Spring Boot (8080)
                           --->  /*           --->  React (fichiers statiques)
```

---

## Stack technique

### Frontend

| Composant         | Technologie              |
|-------------------|--------------------------|
| Framework         | React 19                 |
| Routage           | React Router DOM 7       |
| HTTP              | Axios                    |
| Calendrier        | FullCalendar 6           |
| Icones            | React Icons              |
| Build             | React Scripts (CRA)      |

### Backend

| Composant         | Technologie              |
|-------------------|--------------------------|
| Framework         | Spring Boot 3.5          |
| Securite          | Spring Security + JWT    |
| OAuth2            | Google (Spring OAuth2 Client) |
| ORM               | Spring Data JPA          |
| Base de donnees   | PostgreSQL               |
| Emails            | Spring Mail              |
| Tokens JWT        | jjwt 0.12.6              |

---

## Fonctionnalites

- Inscription et connexion (email/mot de passe ou Google OAuth2)
- Confirmation de compte par email
- Reinitialisation de mot de passe par email
- Tableau de bord avec liste des taches (CRUD complet)
- Calendrier interactif (vue mois/semaine/jour)
- Rappels automatiques par email avant echeance
- Chatbot IA pour gestion des taches en langage naturel
- Decomposition automatique de taches complexes par IA
- Page profil avec modification des informations et suppression de compte
- Formulaire de contact
- Nettoyage automatique des tokens expires

---

## MLOps - Assistant IA

L'application integre un chatbot IA qui communique avec l'API REST backend pour gerer les taches de l'utilisateur.

### Pipeline d'inference

```
Utilisateur  --->  Chatbot (React)  --->  Groq API  --->  LLM (llama-3.3-70b-versatile)
                                                              |
                                                              v
                                                    Reponse JSON structuree
                                                              |
                                                              v
                                                    Appel API backend (CRUD taches)
```

### Modeles utilises

| Fournisseur | Modele                    | Usage                          |
|-------------|---------------------------|--------------------------------|
| Groq (LPU)  | llama-3.3-70b-versatile   | Chatbot + decomposition        |
| Ollama      | mistral / qwen2.5         | Inference locale (dev/test)    |

### Fonctionnement Ollama (local)

En developpement, l'inference peut etre executee localement via Ollama :

```bash
ollama serve
ollama pull mistral
```

L'application pointe alors sur `http://localhost:11434/api/generate`.

### Fonctionnement Groq (production)

En production, l'inference est deleguee a Groq (API compatible OpenAI) pour des temps de reponse inferieurs a 2 secondes grace au LPU.

Configuration dans `frontend/src/docs/groqConfig.js` :

```
GROQ_URL   = https://api.groq.com/openai/v1/chat/completions
GROQ_MODEL = llama-3.3-70b-versatile
```

---

## DevSecOps

### Securite applicative

- Authentification JWT avec cookies HttpOnly (SameSite=None; Secure)
- Hachage des mots de passe (BCrypt via Spring Security)
- Protection CORS configuree globalement dans SecurityConfig
- Filtrage des requetes par JwtAuthenticationFilter
- Annotations @JsonIgnore sur les champs sensibles (mot de passe, tokens)
- Validation des tokens de confirmation et de reinitialisation avec expiration
- OAuth2 Google avec creation automatique de compte

### Infrastructure

- VPS Debian avec Nginx en reverse proxy
- HTTPS via certificat SSL (Let's Encrypt)
- Separation frontend (fichiers statiques) / backend (service systemd)
- Base de donnees PostgreSQL avec acces restreint par mot de passe
- Nettoyage automatique des comptes non confirmes et tokens expires (CleanUpService)

### CI/CD

- Build frontend : `npm run build` puis deploiement via rsync
- Build backend : `mvn clean package` puis deploiement du JAR via rsync
- Service backend gere par systemd (`dontforget.service`)

---

## Installation locale

### Prerequis

- Java 21+
- Node.js 18+
- PostgreSQL 15+
- Maven 3.9+

### Backend

```bash
cd backend/demo
cp src/main/resources/application.yaml.example src/main/resources/application.yaml
# Configurer la base de donnees, les cles JWT, OAuth2 et SMTP
./mvnw spring-boot:run
```

### Frontend

```bash
cd frontend
npm install
npm start
```

L'application est accessible sur `http://localhost:3000`.

---

## Deploiement

### Frontend

```bash
cd frontend
npm run build
rsync -a build/ user@dontforget.site:~/dontforget-build/
# Sur le VPS :
sudo rsync -a --delete ~/dontforget-build/ /var/www/
```

### Backend

```bash
cd backend/demo
./mvnw clean package -DskipTests
rsync target/dontForget-0.0.1-SNAPSHOT.jar user@dontforget.site:~/
# Sur le VPS :
sudo systemctl restart dontforget.service
```

---

## Auteur

Projet developpe par Nazim.

Site : [https://dontforget.site](https://dontforget.site)
