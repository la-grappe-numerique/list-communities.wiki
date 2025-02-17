# Comment ça fonctionne

Ce document explique le fonctionnement du système de gestion des événements communautaires.

## Vue d'ensemble

Le projet utilise GitHub Actions pour automatiser plusieurs workflows :
- Synchronisation des événements depuis Meetup
- Ajout d'événements via les issues GitHub
- Génération des calendriers iCal
- Mise à jour des READMEs
- Déploiement du site avec Docsify

```mermaid
graph TD
    A[Sources Événements] --> B{GitHub Actions}
    B -->|sync_events.yml| C[Sync Meetup]
    B -->|event-bot.yml| D[Traitement Issues]
    B -->|generate-ical.yml| E[Génération iCal]
    B -->|deploy-site.yml| F[Déploiement Site]
    
    C --> G[(events.json communauté)]
    D --> G
    G --> H[Génération events.json global]
    H --> I[Mise à jour READMEs]
    I --> F
```

## Structure du projet

```
project/
├── .github/
│   ├── workflows/
│   │   ├── sync-events.yml
│   │   ├── event-bot.yml
│   │   ├── generate-ical.yml
│   │   └── deploy-site.yml
│   ├── ISSUE_TEMPLATE/
│   │   └── event.yml
│   └── scripts/
│       ├── utils/
│       │   ├── __init__.py
│       │   └── event_matcher.py
│       ├── sync_events.py
│       ├── process_event_issue.py
│       ├── generate_global_events.py
│       ├── generate_ical.py
│       └── update_readme.py
├── community1/
│   ├── events_src.json
│   ├── events.json
│   ├── events.ics
│   └── README.md
├── community2/
│   └── ...
├── events.json
├── events.ics
└── README.md
```

## Structure des données

### events_src.json
```json
{
  "type": "meetup",
  "url": "group-name",
  "status": [
    "upcoming",
    "past"
  ]
}
```

### events.json
```json
[
  {
    "title": "Titre de l'événement",
    "date": "2025-02-20T18:30:00",
    "url": "https://...",
    "description": "Description de l'événement",
    "communities": ["communaute-1", "communaute-2"],
    "location": "Lieu de l'événement",
    "is_online": false
  }
]
```

## Composants principaux

### Event Matcher (`event_matcher.py`)
- Logique centralisée pour la comparaison et la correspondance des événements
- Détecte les doublons entre communautés en se basant sur :
  - URL (correspondance exacte)
  - Date et heure (correspondance exacte)
  - Lieu (comparaison normalisée)
  - Titre (score de similarité > 70%)
- Gère la fusion des événements multi-communautés

### Affichage du Calendrier (`calendar.js`)
- Utilise FullCalendar pour l'affichage
- Design responsive :
  - Vue liste sur mobile (< 768px)
  - Vue calendrier sur desktop (≥ 768px)
- Support des liens dynamiques basés sur l'URL courante
- Gestion des popovers pour les détails d'événements

## Configuration de FullCalendar

### Fonctionnalités principales :
```javascript
const calendar = new FullCalendar.Calendar(calendarEl, {
    // Thème Bootstrap 5
    themeSystem: 'bootstrap5',
    
    // Vue responsive
    initialView: getInitialView(),  // 'listMonth' ou 'dayGridMonth'
    
    // Configuration de la barre d'outils
    headerToolbar: {
        left: 'prev,next today',
        center: 'title',
        right: 'dayGridMonth,listMonth'
    },
    
    // Localisation en français
    locale: 'fr',
    
    // Gestion des événements
    eventDidMount: function(info) {
        // Configuration des popovers
    }
});
```

### Gestion des multi-communautés :
- Affichage des communautés en liste avec séparateur "&"
- Liens dynamiques vers chaque communauté
- Compatibilité rétroactive avec le format mono-communauté

### Responsive design :
```javascript
// Détection initiale
function getInitialView() {
    return window.innerWidth < 768 ? 'listMonth' : 'dayGridMonth';
}

// Changement à la redimension
windowResize: function(arg) {
    const newView = window.innerWidth < 768 ? 'listMonth' : 'dayGridMonth';
    calendar.changeView(newView);
}
```

## Workflows

### 1. Synchronisation des événements

```mermaid
sequenceDiagram
    participant M as Meetup API
    participant S as Script Sync
    participant G as Générateur Global
    participant R as Repository
    
    S->>R: Lecture events_src.json
    S->>M: Requête événements
    M-->>S: Données événements
    S->>R: Mise à jour events.json communauté
    G->>R: Lecture tous events.json
    G->>G: Fusion des doublons
    G->>R: Création events.json global
```

**Déclencheurs** :
- Cron quotidien
- Manuel via workflow_dispatch

### 2. Ajout d'événements via Issues

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant I as Issue
    participant E as Event Bot
    participant R as Repository
    
    U->>I: Crée une issue
    I->>E: Déclenche event-bot
    E->>R: Lit les événements existants
    E->>E: Vérifie les doublons
    E->>R: Crée/Met à jour events.json
    E->>R: Crée Pull Request
```

**Déclencheurs** :
- Création d'issue avec le template événement

### 3. Génération iCal et mise à jour README

```mermaid
sequenceDiagram
    participant R as Repository
    participant G as Générateur
    participant F as Fichiers
    
    R->>G: events.json modifié
    G->>F: Génère .ics
    G->>F: Met à jour READMEs
    G->>R: Commit changements
```

**Déclencheurs** :
- Après sync-events
- Après merge de PR
- Manuel via workflow_dispatch

## Points importants

1. **Événements multi-communautés**
   - Les événements peuvent appartenir à plusieurs communautés
   - Détection des doublons entre communautés
   - Fusion automatique dans events.json global

2. **Dépendances des fichiers**
   - Les fichiers events.json des communautés sont indépendants
   - Le events.json global est généré à partir des fichiers communautaires
   - Les READMEs et fichiers iCal dépendent des deux

3. **Locales**
   - Nécessite fr_FR.UTF-8 pour le formatage des dates
   - Configuré dans les étapes des workflows

4. **Organisation du code**
   - Utilitaires partagés dans utils/
   - Chaque script a une responsabilité unique
   - Logique commune centralisée dans EventMatcher

## Dépannage

1. **Problèmes de synchronisation**
   - Vérifier l'URL Meetup dans events_src.json
   - Vérifier les permissions d'accès API
   - Vérifier les critères de correspondance dans EventMatcher

2. **Événements en double**
   - Revoir la logique de comparaison EventMatcher
   - Vérifier la normalisation des lieux
   - Vérifier les formats de date/heure

3. **Problèmes d'affichage**
   - Vérifier les breakpoints responsives de calendar.js
   - Vérifier la configuration base URL de Docsify
   - Vérifier la génération des liens communautaires