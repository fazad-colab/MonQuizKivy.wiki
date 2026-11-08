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