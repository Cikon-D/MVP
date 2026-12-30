# MVP — Art Sharing & Rating App

A full-stack practice build: a **React + MUI** client and an **Express + Sequelize** API for sharing artwork and rating it.

## What is inside

- **Client (`client/`)** — Vite + React interface with sign-in, sign-up, media cards, profiles and art/rating views.
- **Server (`server/`)** — Express API with user, art and rating routes; MySQL through Sequelize; password hashing with bcrypt and JWT sessions.
- **Database models** — users, art and ratings, with user/art/rating relationships.

## Run locally

### API

```powershell
cd server
npm install
Copy-Item .env.example .env   # fill in your database details and a strong JWT secret
npm start                     # http://localhost:8080
```

Create a MySQL database named in `DB_NAME` (default `Digital_Art_Galery`) before starting the API. Tables are defined with Sequelize; sync them in your local setup if they do not exist yet.

### Client

```powershell
cd client
npm install
npm run dev
```

The client points at `http://localhost:8080`; adjust the API URL if you use a different port.

## Security note

This repository originally hardcoded local demo database credentials and a placeholder JWT secret. The current commit reads `DB_*` and `JWT_SECRET` from environment variables and ships only a `.env.example`. If you deploy it, set a real `JWT_SECRET` and rotate any credentials that were ever reused outside local development.

## Credits

The server starter package credits **Houssem Bouraoui** in `server/package.json`; this repository is the full-stack practice project built on that starter.
