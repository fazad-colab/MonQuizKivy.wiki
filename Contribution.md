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