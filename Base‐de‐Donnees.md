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