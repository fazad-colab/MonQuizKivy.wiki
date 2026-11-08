# 🔌 API Backend (Flask)

Base URL : `https://<votre-domaine>/api`

## Authentification
- À l'inscription et à la connexion, le serveur renvoie un **jeton** (Bearer).
- Toutes les routes protégées attendent l'en-tête 
- Le jeton est stocké **haché (SHA-256)** en base. Durée : **180 jours**.

### Routes publiques (aucun jeton requis)
- `GET  /api/ping`
- `GET  /api/programme`
- `POST /api/inscription`
- `POST /api/connexion`
- `POST /api/verifier_email`
- `POST /api/renvoyer_code`

### Routes admin
En plus du jeton, elles exigent :X-Admin-Token: <ADMIN_TOKEN>

