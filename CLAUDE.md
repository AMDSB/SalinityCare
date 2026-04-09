# SalinityCare — Contexte projet pour Claude Code

## Description
Application mobile Flutter destinée aux agriculteurs sénégalais pour surveiller
et corriger la salinité des sols via un système IoT (capteurs + pompe + LoRa).

## Stack technique
- Flutter (Dart) — application mobile
- Firebase Auth — authentification email/password
- Cloud Firestore — base de données temps réel
- Firebase Messaging — notifications push
- Firebase Storage — stockage images

## Cible utilisateur
Agriculteurs sénégalais, faible niveau de lecture → interface très visuelle,
icônes larges, peu de texte, français simple.

## Compatibilité
- iPhone 13 Pro Max (cible principale)
- Android (secondaire)

---

## Structure des dossiers à créer

```
lib/
├── main.dart
├── firebase_options.dart
│
├── screens/
│   ├── welcome_screen.dart
│   ├── auth/
│   │   ├── login_screen.dart
│   │   └── register_screen.dart
│   ├── home/
│   │   └── home_screen.dart
│   ├── parcelles/
│   │   ├── parcelles_screen.dart
│   │   └── parcelle_detail_screen.dart
│   ├── actions/
│   │   └── actions_screen.dart
│   ├── systeme/
│   │   └── systeme_screen.dart
│   └── parametres/
│       └── parametres_screen.dart
│
├── widgets/
│   ├── bottom_nav_bar.dart
│   ├── salinity_indicator.dart
│   ├── parcelle_card.dart
│   ├── alert_banner.dart
│   └── stat_card.dart
│
├── services/
│   ├── auth_service.dart
│   ├── firestore_service.dart
│   ├── notification_service.dart
│   └── iot_service.dart
│
├── models/
│   ├── parcelle.dart
│   ├── mesure.dart
│   └── utilisateur.dart
│
└── utils/
    ├── constants.dart
    └── theme.dart

assets/
├── images/
└── icons/
```

---

## Conventions de code

- Toujours utiliser `StatelessWidget` quand il n'y a pas d'état local
- Nommer les fichiers en `snake_case`
- Nommer les classes en `PascalCase`
- Chaque écran est dans son propre dossier sous `screens/`
- Chaque service Firebase a son propre fichier dans `services/`
- Les modèles de données sont dans `models/`
- Les couleurs et styles globaux sont dans `utils/theme.dart`
- Les constantes (seuils de salinité, etc.) sont dans `utils/constants.dart`

---

## Palette de couleurs (dans utils/theme.dart)

- Vert normal  : #2E7D32 — salinité OK
- Orange alerte: #F57C00 — salinité modérée
- Rouge danger : #C62828 — salinité élevée
- Fond clair   : #F5F5F5
- Texte        : #212121

---

## Navigation — 5 onglets (BottomNavigationBar)

1. Accueil     → home_screen.dart
2. Parcelles   → parcelles_screen.dart
3. Actions     → actions_screen.dart
4. Système     → systeme_screen.dart
5. Paramètres  → parametres_screen.dart

---

## Modèles de données Firestore

### Collection `parcelles`
```
parcelles/{parcelleId}
  - nom: String
  - superficie: double (en hectares)
  - localisation: GeoPoint
  - seuil_alerte: double (taux de salinité max toléré)
  - created_at: Timestamp
```

### Sous-collection `mesures`
```
parcelles/{parcelleId}/mesures/{mesureId}
  - valeur: double (taux de salinité en mS/cm)
  - timestamp: Timestamp
  - statut: String ("normal" | "alerte" | "danger")
```

### Collection `utilisateurs`
```
utilisateurs/{userId}
  - nom: String
  - email: String
  - telephone: String
  - region: String
  - created_at: Timestamp
```

---

## Instructions pour Claude Code

Quand je te demande de créer un fichier :
1. Respecte toujours la structure de dossiers ci-dessus
2. Utilise toujours les couleurs définies dans `utils/theme.dart`
3. Les textes sont en français simple
4. Les boutons doivent être larges (hauteur minimum 56px)
5. Toujours gérer les états de chargement et d'erreur
6. Toujours ajouter les imports nécessaires en haut du fichier