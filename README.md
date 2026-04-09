# 🌱 SalinityCare

> Application mobile de surveillance et correction de la salinité des sols pour les agriculteurs sénégalais.

---

## 📖 Description

SalinityCare est une application Flutter connectée à un système IoT (capteurs + pompe + LoRa) qui permet aux agriculteurs de :
- **Surveiller** en temps réel la salinité de leurs parcelles
- **Recevoir des alertes** quand le taux de sel devient dangereux
- **Corriger automatiquement** le sol via une pompe connectée
- **Suivre l'historique** de leurs parcelles

L'interface est conçue pour être **très visuelle et simple**, adaptée aux utilisateurs ayant un faible niveau de lecture.

---

## 🏗️ Stack technique

| Technologie | Usage |
|---|---|
| Flutter (Dart) | Application mobile (iOS & Android) |
| Firebase Auth | Authentification des utilisateurs |
| Cloud Firestore | Base de données en temps réel |
| Firebase Messaging | Notifications push |
| IoT (LoRa + capteurs) | Mesure de salinité sur le terrain |

---

## 📱 Compatibilité

- iPhone 13 Pro Max (cible principale)
- Android (support secondaire)

---

## 🗂️ Structure du projet

```
lib/
├── main.dart                  # Point d'entrée + init Firebase
├── screens/
│   ├── home_screen.dart       # Accueil — vue globale des parcelles
│   ├── parcelles_screen.dart  # Liste et détail des parcelles
│   ├── actions_screen.dart    # Actions manuelles / automatiques
│   ├── systeme_screen.dart    # État du système IoT
│   └── parametres_screen.dart # Paramètres utilisateur
├── widgets/
│   ├── salinity_card.dart     # Carte d'état d'une parcelle
│   ├── alert_banner.dart      # Bannière d'alerte
│   └── bottom_nav.dart        # Barre de navigation
├── services/
│   ├── auth_service.dart      # Authentification Firebase
│   ├── firestore_service.dart # Lecture/écriture Firestore
│   └── iot_service.dart       # Communication avec les capteurs
└── models/
    ├── parcelle.dart           # Modèle d'une parcelle
    └── mesure.dart             # Modèle d'une mesure de salinité
```

---

## 🧭 Navigation — 5 onglets

| # | Onglet | Description |
|---|---|---|
| 1 | 🏠 Accueil | Vue d'ensemble, alertes du jour, état général |
| 2 | 🌾 Parcelles | Liste des parcelles, détails et historique |
| 3 | ⚡ Actions | Déclencher/arrêter la correction, mode auto |
| 4 | 📡 Système | État des capteurs, batterie, connexion LoRa |
| 5 | ⚙️ Paramètres | Compte, langue, seuils d'alerte |

---

## 🎨 Design

- **Langue** : Français simple
- **Interface** : Très visuelle — couleurs, icônes, peu de texte
- **Boutons** : Larges et accessibles
- **Palette** :
  - 🟢 Vert — salinité normale
  - 🟠 Orange — salinité modérée (attention)
  - 🔴 Rouge — salinité élevée (danger)

---

## 🚀 Installation & lancement

### Prérequis
- Flutter SDK installé (`flutter doctor` doit être ✓)
- Node.js installé
- Un compte Firebase
- Claude Code (`npm install -g @anthropic-ai/claude-code`)

### Démarrage

```bash
# Cloner le projet
git clone https://github.com/ton-repo/salinitycare.git
cd salinitycare

# Installer les dépendances
flutter pub get

# Configurer Firebase
flutterfire configure

# Lancer l'app
flutter run
```

---

## 🤖 Développement avec Claude Code

Ce projet est développé avec l'aide de Claude Code. Pour démarrer une session :

```bash
claude
```

Le fichier `CLAUDE.md` à la racine contient le contexte complet du projet pour guider l'IA.

---

## 📋 Roadmap

- [ ] Authentification (connexion / inscription)
- [ ] Écran Accueil avec état des parcelles
- [ ] Écran Parcelles avec détail et historique
- [ ] Écran Actions (correction manuelle / automatique)
- [ ] Écran Système (état IoT)
- [ ] Notifications push Firebase
- [ ] Mode hors-ligne

---

## 👨‍🌾 Contexte

Projet conçu pour les **agriculteurs sénégalais** dont les terres sont affectées par la salinisation des sols, un problème majeur dans les zones côtières et les vallées irriguées du Sénégal.

---

*SalinityCare — Prenez soin de vos terres.* 🌱