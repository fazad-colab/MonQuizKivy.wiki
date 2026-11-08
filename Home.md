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