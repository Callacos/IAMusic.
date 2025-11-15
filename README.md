# 🎵 IAMusic – Générateur intelligent de playlists Spotify

IAMusic est une application web connectée à l’API Spotify qui recommande et joue automatiquement des playlists en fonction **de l’humeur, de l’activité ou des goûts musicaux** de l’utilisateur.  
Grâce à une **IA locale** (Ollama) et à un **système de mots-clés intelligents**, IAMusic comprend les phrases naturelles (ex. *"je veux me détendre après le travail"*) et sélectionne la playlist la plus adaptée.

---

## 🚀 Fonctionnalités principales

- 🔐 **Authentification sécurisée** via OAuth 2.0 (Spotify)
- 🎧 **Lecture automatique** des playlists sur le compte utilisateur
- 🧠 **IA intégrée** (Ollama) pour analyser les phrases et extraire les mots-clés pertinents
- 🗝️ **Gestion des préférences musicales** et historique personnel
- 🧩 **Architecture modulaire** (Flask + SQLite)
- 📱 **Interface responsive** adaptée à tous les écrans
- ⚙️ **Admin Panel** pour modifier l’artiste ou le titre de la semaine
- 🔒 **Protection RGPD** : aucun mot de passe ni donnée sensible stockée en clair

---

## 🧠 Comment ça marche

1. L’utilisateur saisit une phrase décrivant son envie ou son humeur.  
2. L’IA locale (Ollama avec modèle Gemma 2B) extrait les **mots-clés** musicaux de la phrase.  
3. Le back-end Flask interroge la **base SQLite (music.db)** pour trouver la playlist associée.  
4. Si aucun mot-clé n’est trouvé, une **playlist par défaut** est proposée.  
5. IAMusic lance la lecture directement sur le compte Spotify de l’utilisateur.

---

## 🧩 Stack technique

| Couche | Technologies utilisées |
|--------|-------------------------|
| **Front-end** | HTML5, CSS3, JavaScript |
| **Back-end** | Python (Flask), Spotipy, Requests |
| **Base de données** | SQLite (prévue migration PostgreSQL) |
| **IA** | Ollama (modèle Gemma 2B instruct) |
| **Authentification** | OAuth 2.0 via Spotify API |
| **Déploiement** | Render (HTTPS, SSL automatique) |

---

## 🧱 Architecture simplifiée

