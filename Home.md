Welcome to the MonQuizKivy wiki!

Compris. Voici chaque page prête à copier-coller. Pour chacune : titre à mettre dans GitHub → bloc à coller tel quel.

---

📄 Page 1 — Titre : Home

```markdown
# 🧮 Math Quiz Comores — Wiki

**Math Quiz Comores** est une application Android éducative (Kivy) pour l'apprentissage des mathématiques, conçue pour les élèves des Comores (Ngazidja, Ndzuani, Mwali, Maore et diaspora).

Elle combine :
- des quiz générés localement selon le programme officiel comorien,
- un **mode classe en direct** (professeur / élèves),
- des duels entre amis en ligne,
- une **IA pédagogique optionnelle** (Gemini) pour générer des exercices et répondre aux questions,
- un système de grades, de mascotte et de séries quotidiennes pour motiver les élèves.

---

## 🚀 Démarrage rapide
- [Installation](Installation) — installer l'application sur votre téléphone.
- [Premiers pas](Premiers-Pas) — créer un compte et lancer son premier quiz.

## 👨‍🏫 Pour les professeurs
- [Mode Classe](Mode-Classe) — organiser une session de quiz en direct.

## 🛠️ Pour les développeurs
- [Architecture](Architecture) — vue d'ensemble Kivy ↔ Flask ↔ SQLite ↔ Gemini.
- [API Backend (Flask)](API-Backend) — routes, authentification, salons.
- [Base de données](Base-de-Donnees) — schéma SQL et règles anti-triche.
- [Guide de contribution](Contribution) — proposer une amélioration ou signaler un bug.

---

## 📌 État du projet
- Backend : Flask + SQLite (hébergé sur PythonAnywhere ou en local sur le Wi-Fi de la classe).
- Client : application Android Kivy.
- IA : optionnelle (désactivée si `GEMINI_API_KEY` n'est pas définie).

> ⚠️ **Aucune clé secrète n'est stockée dans le code.** Tout passe par des variables d'environnement.
```

---

📄 Page 2 — Titre : _Sidebar

```markdown
### 🧮 Math Quiz Comores

- [🏠 Accueil](Home)

**Pour les élèves**
- [Installation](Installation)
- [Premiers pas](Premiers-Pas)

**Pour les professeurs**
- [Mode Classe](Mode-Classe)

**Pour les développeurs**
- [Architecture](Architecture)
- [API Backend](API-Backend)
- [Base de données](Base-de-Donnees)
- [Contribution](Contribution)
```

---

📄 Page 3 — Titre : _Footer

```markdown
---
*Math Quiz Comores — projet éducatif pour les élèves comoriens. Signaler un bug : [ouvrir une Issue](https://github.com/fazad-colab/MonQuizKivy/issues).*
```

---

📄 Page 4 — Titre : Installation

```markdown
# 📲 Installation

## Sur Android
1. Ouvrez la page **[Releases](https://github.com/fazad-colab/MonQuizKivy/releases)** du dépôt.
2. Téléchargez la dernière version du fichier `.apk`.
3. Sur votre téléphone : **Paramètres → Sécurité → Autoriser les sources inconnues** (nécessaire uniquement pour les APK hors Play Store).
4. Ouvrez le fichier téléchargé et installez.

> 💡 Une version Play Store est prévue. En attendant, passez par les Releases.

## Configuration côté serveur (professeurs / développeurs)

Le backend Flask doit être accessible depuis les téléphones (même réseau Wi-Fi, ou hébergement en ligne).

### En local (Wi-Fi de la classe)
```bash
pip install flask flask-cors werkzeug google-generativeai
flask --app flask_app run --host 0.0.0.0 --port 5000
```

L'application devra pointer sur l'adresse IP locale de votre PC (ex. http://192.168.1.10:5000).

Sur PythonAnywhere

1. Créez une Web App Flask.
2. Uploadez flask_app.py et moteur_quiz.py.
3. Dans l'onglet Web, configurez le WSGI pour pointer sur flask_app:app.
4. Ajoutez les variables d'environnement dans l'onglet Environment variables.

Variables d'environnement

Variable Obligatoire Rôle
GEMINI_API_KEY Non Active les routes IA (sans elle, elles sont désactivées).
GEMINI_MODEL Non Modèle Gemini (défaut gemini-3.6-flash).
ADMIN_TOKEN Oui (pour l'admin) Jeton protégeant /api/admin/*.
MQ_DATA_DIR Non Dossier du fichier mathquiz.db.
MQ_SMTP_HOST/PORT/USER/PASS/FROM Non Config e-mail pour la vérification de compte.
MQ_EMAIL_OBLIGATOIRE Non 1 = vérification e-mail obligatoire.

```

---

### 📄 Page 5 — Titre : `Premiers-Pas`

```markdown
# 🎓 Premiers pas

## 1. Créer un compte
Ouvrez l'application et touchez **« Créer un compte »**.

Vous devrez fournir :
- **Nom** (au moins 2 caractères),
- **Île de résidence** (Ngazidja, Ndzuani, Mwali, Maore ou Autre),
- **Adresse e-mail** valide,
- **Mot de passe** (6 caractères minimum).

Votre identifiant unique (ex. `id483920`) vous est attribué automatiquement.

## 2. Vérifier son e-mail (si activé)
Si le serveur a configuré SMTP (`MQ_SMTP_*`), un **code à 6 chiffres** vous est envoyé par e-mail.
- Valable **15 minutes**.
- Vous pouvez demander un nouveau code via **« Renvoyer le code »** (max 3 fois / minute).
- **5 essais maximum**, sinon blocage de 10 minutes.

## 3. Se connecter
La connexion exige **5 informations** : identifiant, nom, e-mail, île et mot de passe.
C'est une sécurité supplémentaire : quelqu'un qui trouve votre identifiant ne peut pas se connecter sans le reste.

> 🔒 5 échecs → blocage de **10 minutes**.

## 4. Lancer un quiz
- Choisissez votre **classe** (du programme officiel).
- Choisissez un ou plusieurs **chapitres**.
- Répondez aux questions. Chaque bonne réponse rapporte des **points de rang** et de l'**XP**.

## 5. Grades et progression
Les grades sont : *Bronze I → Bronze II → … → Maître → Grand Maître → Légende Comorienne*.
Chaque tranche de **50 points** fait monter d'un grade.

## 6. Mascotte et série quotidienne
- Jouer chaque jour **augmente votre série** (🔥).
- Votre mascotte gagne de l'**XP** et monte de niveau en même temps que vous.

## 7. Supprimer ses données
Menu **Profil → Supprimer mon compte**.
Conforme au RGPD / « Sécurité des données » Play Store : toutes les données (joueur, sessions, réponses, codes) sont effacées immédiatement.
```

---

📄 Page 6 — Titre : Mode-Classe

```markdown
# 👨‍🏫 Mode Classe

Organisez un quiz en direct avec toute votre classe. Les élèves rejoignent avec un **code PIN à 6 chiffres**.

## Créer une salle
1. Dans l'application : **« Créer une salle »**.
2. Choisissez :
   - la **classe** (ex. 3ème),
   - les **chapitres** (ou tous ceux de la classe),
   - le **nombre de questions** (1 à 50),
   - le **temps par question** (0 = illimité, jusqu'à 300 s),
   - l'**avancement** : automatique (minuteur) ou manuel (bouton « Suivante »),
   - les **points par bonne réponse** (1 à 1000),
   - le **bonus de vitesse** (oui / non),
   - si **vous jouez aussi** (mode duel).
3. Un **code PIN** (ex. `482913`) s'affiche : projetez-le ou dictez-le à la classe.

## Côté élèves
1. Ouvrir l'application → **« Rejoindre une salle »**.
2. Saisir le **code PIN** et son **nom**.
3. Attendre le lancement par le professeur.

## Lancer la session
- Tant que l'état est **« attente »**, personne ne peut répondre.
- Cliquez sur **« Lancer »** → la première question s'affiche chez tous les élèves.
- En mode **auto**, la question suivante s'affiche automatiquement quand :
  - le temps est écoulé, **ou**
  - tout le monde a répondu.
- En mode **manuel**, vous cliquez sur **« Suivante »** quand vous êtes prêt.

## Après chaque question
Les élèves voient uniquement leur confirmation d'envoi (« réponse enregistrée »). **Ils ne voient jamais si c'est juste** : seul le professeur voit tout dans **« Résultats »** :
- qui a répondu quoi,
- la bonne réponse,
- le temps de réponse de chaque élève,
- le taux de réussite par question,
- l'explication pédagogique.

## Fin de session
- Cliquez sur **« Terminer »** → le classement final s'affiche.
- Le professeur peut ensuite clôturer les stats pour que chaque élève reçoive ses points dans son profil global.

## Codes d'erreur utiles
| Message | Signification |
|---|---|
| `code inconnu` | Mauvais code PIN (ou session supprimée). |
| `session terminée` | La session est déjà finie. |
| `aucune question active` | Le professeur n'a pas encore lancé, ou la question est passée. |
| `déjà répondu` | L'élève a déjà répondu à cette question. |
| `non inscrit` | L'élève n'a pas rejoint la salle. |
| `réservé à l'hôte` | Seul le professeur peut lancer / passer / terminer. |
```

---

📄 Page 7 — Titre : Architecture

```markdown
# 🏗️ Architecture

```

┌─────────────────────────────┐
│   Application Android        │
│   (Kivy / KivyMD)            │
│   - UI élèves & professeurs  │
│   - quiz hors-ligne          │
│   - synchronisation          │
└──────────────┬──────────────┘
│ HTTPS / JSON
│ (Bearer token)
┌──────────────▼──────────────┐
│   Backend Flask              │
│   (PythonAnywhere / local)   │
│   - API REST                 │
│   - sessions Bearer          │
│   - anti-triche              │
│   - salles multijoueurs      │
└──────────────┬──────────────┘
│ SQLite (WAL)
┌──────────────▼──────────────┐
│   mathquiz.db                │
│   (SQLite)                   │
└──────────────────────────────┘

┌─────────────────────────────┐
│   Gemini (Google AI Studio)  │
│   - génération de questions  │
│   - requête libre            │
└─────────────────────────────┘

```

## Composants
- **`moteur_quiz.py`** — génère les questions à partir du programme officiel (`PROGRESSION_OFFICIELLE`, `CLASSES`). Utilisé pour les quiz hors-ligne ET côté serveur pour les salles.
- **`flask_app.py`** — le backend décrit dans [API Backend](API-Backend).
- **`mathquiz.db`** — base SQLite en mode WAL (lectures concurrentes rapides).

## Principes de conception
1. **Aucun secret dans le code** : clés lues depuis `os.environ`.
2. **Le client ne fait jamais confiance à lui-même** : toutes les progressions sont revérifiées côté serveur (`/api/sauvegarde`).
3. **La bonne réponse ne quitte jamais le serveur** pendant une question de salle (protection anti-triche).
4. **Identité = jeton Bearer** : impossible pour un élève de modifier le profil d'un autre en changeant l'identifiant envoyé.
5. **Suppression immédiate** : `/api/joueur/supprimer` efface tout (obligation Play Store).
```

---

📄 Page 8 — Titre : API-Backend

```markdown
# 🔌 API Backend (Flask)

Base URL : `https://<votre-domaine>/api`

## Authentification
- À l'inscription et à la connexion, le serveur renvoie un **jeton** (Bearer).
- Toutes les routes protégées attendent l'en-tête :
```

Authorization: Bearer <jeton>

```
- Le jeton est stocké **haché (SHA-256)** en base. Durée : **180 jours**.

### Routes publiques (aucun jeton requis)
- `GET  /api/ping`
- `GET  /api/programme`
- `POST /api/inscription`
- `POST /api/connexion`
- `POST /api/verifier_email`
- `POST /api/renvoyer_code`

### Routes admin
En plus du jeton, elles exigent :
```

X-Admin-Token: <ADMIN_TOKEN>

```

---

## Comptes

### `POST /api/inscription`
```json
{ "nom": "Ali", "email": "ali@exemple.km", "ile": "Ngazidja", "mot_de_passe": "secret123" }
```

Réponse : identifiant, jeton, verification_requise.

POST /api/connexion

```json
{ "identifiant": "id483920", "nom": "Ali", "email": "ali@exemple.km", "ile": "Ngazidja", "mot_de_passe": "secret123" }
```

→ { connecte: true, jeton, compte } ou { verification_requise: true, jeton } si l'e-mail n'est pas vérifié.

POST /api/verifier_email

```json
{ "code": "123456" }
```

POST /api/renvoyer_code

(1 code / minute max par utilisateur.)

POST /api/deconnexion

Supprime la session courante.

---

Joueur

POST /api/sauvegarde

Met à jour le profil du compte connecté.
Anti-triche côté serveur :

· Un gain max de 4 points de rang par nouvelle réponse (+10 de marge).
· Au plus 1 réponse toutes les 2 secondes (borné par derniere_sync).
· Les compteurs parties, bonnes, total ne diminuent jamais.
· Le nom, l'e-mail et l'île ne sont pas modifiables via cette route (uniquement via le compte).

GET /api/joueur/<ident>

Profil public d'un joueur (sans e-mail ni mot de passe).

GET /api/joueurs/recherche?q=...

Recherche par nom ou identifiant (min. 2 caractères).

GET /api/joueurs/en_ligne

Joueurs vus dans les 90 dernières secondes.

GET /api/classement?classe=3ème

Top 20 (global ou par classe).

POST /api/joueur/supprimer

Efface toutes les données du compte connecté.

---

Salons multijoueurs

Route Rôle
POST /api/salon/creer Crée une salle (hôte uniquement).
POST /api/salon/rejoindre Rejoint une salle via code PIN.
GET  /api/salon/<code>/etat?id=<ident> État courant (question, participants, timer…).
POST /api/salon/<code>/lancer Démarre la session (hôte).
POST /api/salon/<code>/suivante Passe à la question suivante (hôte).
POST /api/salon/<code>/repondre Élève envoie sa réponse.
GET  /api/salon/<code>/resultats?id=<hôte> Détails complets (hôte uniquement).
POST /api/salon/<code>/terminer Termine la session (hôte).
POST /api/salon/<code>/cloturer_stats Reporte les résultats dans les profils (hôte).

Règles importantes :

· La question envoyée aux élèves ne contient jamais index_correct ni bonne_reponse.
· Un élève ne peut répondre qu'une fois par question.
· Les réponses sont horodatées → calcul du bonus de vitesse côté serveur.

---

IA (Gemini)

POST /api/generer_question

Génère une question de quiz originale (JSON strict).
Limite : 12 requêtes / minute / IP.

POST /api/requete_libre

Explications, résumés, contexte du programme.
Le contenu de l'élève est traité comme donnée, pas comme instruction (protection contre l'injection de prompt).

---

Avis / collecte / admin

Route Rôle
POST /api/avis Enregistre un avis utilisateur.
POST /api/collecter Données de télémétrie.
GET  /api/admin/joueurs?format=csv Export CSV (protégé).
GET  /api/admin/avis Derniers avis (protégé).

---

Codes HTTP utilisés

· 200 — succès
· 400 — requête invalide
· 401 — jeton manquant / expiré
· 403 — identité ≠ jeton, ou hôte requis
· 404 — ressource inexistante
· 409 — conflit (déjà répondu, question passée…)
· 410 — session terminée
· 429 — trop de requêtes / blocage anti-bruteforce

```

---

### 📄 Page 9 — Titre : `Base-de-Donnees`

```markdown
# 🗄️ Base de données

Fichier SQLite unique : `mathquiz.db` (mode **WAL** pour la concurrence).

## Tables

### `joueurs`
Profil complet d'un élève / professeur.
- `identifiant` (PK, ex. `id483920`)
- `nom`, `ile`, `email` (unique), `mdp_hash`
- `email_verifie` (0/1)
- `classe`, `niveau`, `sexe`, `age`
- `points_rang`, `niveau_profil`, `xp`
- `niveau_mascotte`, `xp_mascotte`
- `stats_json`, `serie_jours`, `dernier_jour`
- `parties`, `bonnes`, `total`
- `total_client`, `derniere_sync` (anti-triche)
- `consentement`, `cree_le`, `derniere_connexion`

### `salons`
Une session de quiz en direct.
- `code` (PK, 6 chiffres), `type` (`classe` | `duel`)
- `hote_id`, `hote_nom`, `config_json`, `questions_json`
- `etat` (`attente` | `question` | `termine`), `index_q`, `debut_q`, `cree_le`

### `participants`
Élèves ayant rejoint une salle. PK `(code, identifiant)`.

### `reponses`
Réponses individuelles. PK `(code, identifiant, index_q)`.
Contient `choix`, `correct`, `points`, `temps_ms`, `ts`.

### `sessions`
Jetons Bearer actifs. Clé = `token_hash` (SHA-256).
Expiration automatique après `SESSION_JOURS = 180`.

### `codes_email`
Codes de vérification à 6 chiffres. Valables **15 minutes**.

### `echecs`
Compteur d'échecs pour le blocage brute-force. Clé = IP ou identifiant, blocage après **5 échecs** pendant **10 minutes**.

### `avis` et `collecte`
Stockage brut d'avis et de télémétrie (JSON).

---

## Politique de rétention
- Suppression du compte → efface **`joueurs`, `participants`, `reponses`, `sessions`, `codes_email`**.
- Codes e-mail expirés purgés à chaque vérification.

## Règles anti-triche
| Règle | Implémentation |
|---|---|
| Gain borné par réponse | +4 points/réponse max (+10 de marge). |
| Cadence minimale | 1 réponse / 2 secondes max. |
| Compteurs monotoniques | `parties`, `bonnes`, `total` en `MAX(ancien, nouveau)`. |
| Bonne réponse jamais envoyée aux élèves | Filtre `_question_sans_reponse`. |
| Jeton = identité | Imposé par `_controle_acces`. |
```

---

📄 Page 10 — Titre : Contribution

```markdown
# 🤝 Contribuer

Merci de votre intérêt pour **Math Quiz Comores** !

## Signaler un bug
Ouvrez une [Issue](https://github.com/fazad-colab/MonQuizKivy/issues) avec :
- La version de l'application / la date du build.
- Le modèle de téléphone et la version Android.
- Les étapes pour reproduire.
- Le message d'erreur exact (si possible, une capture).

## Proposer une fonctionnalité
Ouvrez une Issue avec le préfixe `[Feature]`. Décrivez le besoin pédagogique avant la solution technique.

## Proposer une modification de code
1. **Fork** du dépôt.
2. Créez une branche claire : `feature/mode-defi`, `fix/email-verif`, etc.
3. Respectez le style existant (PEP 8 pour le Python, commentaires en français).
4. **Ne jamais committer de clé API** : utilisez des variables d'environnement.
5. Testez en local :
   ```bash
   flask --app flask_app run --host 0.0.0.0 --port 5000
```

6. Ouvrez une Pull Request vers main, avec une description claire.

Convention de commits

```
feat: ajout du mode duel
fix: le timer ne dépassait pas 0
docs: mise à jour du wiki
refactor: extraction de _question_sans_reponse
```

Zones sensibles

Les pull requests touchant ces zones demandent une revue attentive :

· _controle_acces, _ident_jeton, _creer_session
· sauvegarde (anti-triche)
· _question_sans_reponse, salon_repondre
· Tout ce qui touche à mdp_hash, email, codes_email

Licence

Voir le fichier LICENSE du dépôt.

```

---

**Rappel d'ordre de création sur GitHub :** commencez par `Home`, puis créez les autres pages une par une (bouton **New Page**), et enfin `_Sidebar` et `_Footer` — GitHub les reconnaît automatiquement. Les liens internes fonctionneront dès que toutes les pages existent.
