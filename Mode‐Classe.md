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