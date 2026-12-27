# E-it-school-backoffice

## Description

Back-office (API REST) de **E-IT-School**, une plateforme en ligne de formation. Le serveur, écrit en Node.js avec Express, expose une authentification par JWT et une gestion de ressources pédagogiques, avec persistance dans MongoDB via Mongoose.

## Fonctionnalités / Contenu

- **Authentification** (`routes/auth.js`) :
  - `POST /api/auth/register` : inscription, mot de passe haché avec `bcryptjs`
  - `POST /api/auth/login` : connexion, renvoie un jeton JWT valable 1 heure
- **Ressources pédagogiques** (`routes/resources.js`) :
  - `POST /api/resources` : ajouter une ressource (`title`, `description`, `type` — tous requis)
  - `GET /api/resources` : lister toutes les ressources
- **Modèles Mongoose** (`models/`) : `User` (username unique, mot de passe) et `Resource` (title, description, type)

Il n'y a pas d'interface web dans ce dépôt : c'est uniquement le serveur/API. Il n'y a pas non plus de route protégée par vérification du JWT dans le code actuel (le jeton est émis au login, mais aucun middleware ne le contrôle).

## Installation

Prérequis :

- [Node.js](https://nodejs.org/) (version 14.x ou supérieure)
- [MongoDB](https://www.mongodb.com/try/download/community) (version 5.x ou supérieure), lancé en local — le serveur se connecte à `mongodb://localhost/e-it-school` (adresse codée en dur dans `server.js`)

```bash
git clone https://github.com/elhadji4/E-it-school-backoffice.git
cd E-it-school-backoffice
npm install
```

Sur Windows, MongoDB s'installe depuis le site officiel (installateur `.msi`, installation « Complete », option « Install MongoDB as a Service » cochée) ; si besoin, ajouter `C:\Program Files\MongoDB\Server\<version>\bin` au `PATH` via les variables d'environnement système.

## Utilisation

```bash
npm start
```

Le serveur écoute sur le port 3000 par défaut (variable d'environnement `PORT` si définie) et affiche `Server running on port 3000`.

Exemple :

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "password": "motdepasse"}'

curl http://localhost:3000/api/resources
```

## Technologies

- Node.js, Express 4
- MongoDB / Mongoose 8
- `bcryptjs` (hachage des mots de passe), `jsonwebtoken` (JWT), `body-parser`

## Points connus

- Le secret de signature JWT est codé en dur (`'secret'` dans `routes/auth.js`) : à remplacer par une variable d'environnement avant tout usage réel.
- `npm test` n'est pas configuré (script par défaut qui affiche « no test specified »).
