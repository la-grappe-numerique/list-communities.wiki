# Comment ça fonctionne

Ce document explique le fonctionnement de ce dépot, et notamment du système de gestion des événements communautaires.

## Vue d'ensemble

Le projet utilise GitHub Actions pour automatiser plusieurs workflows :
- Synchronisation des événements depuis Meetup
- Ajout d'événements et de communautés via les issues GitHub
- Génération des calendriers iCal
- Mise à jour des READMEs
- Déploiement du site avec Docsify

```mermaid
graph TD
    A[Sources] --> B{GitHub Actions}
    B -->|sync_events.yml| C[Sync Meetup]
    B -->|event-bot.yml| D[Process Events]
    B -->|community-bot.yml| E[Process Community]
    D & E --> F[Parse Issue Data]
    C --> G[events.json communauté]
    F --> G
    G --> H[Generate Global]
    H --> I[Update READMEs]
    I --> J[Deploy Site]
```
## Fonctionalités et workflows

### 1. Synchronisation des événements

Lorsque la communauté est sur meetup (uniquement pour le moment), elle peut configurer la synchronisation de ces évènements via le fichier `events_src.json` (voir structure du fichier plus bas).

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
- Manuel

### 2. Gestion des communautés

Pour initialiser une communauté, on peut passer par une issue :

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant I as Issue
    participant C as Community Bot
    participant R as Repository
    
    U->>I: Crée une issue (template community)
    I->>C: Déclenche community-bot
    C->>C: Parse les données
    C->>C: Valide le format du nom
    
    alt Nom valide
        C->>R: Crée branche
        C->>R: Crée README.md
        C->>R: Crée events.json vide
        opt Si Meetup configuré
            C->>R: Crée events_src.json
        end
        C->>R: Crée Pull Request
        C->>I: Ajoute label 'processed'
    else Nom invalide
        C->>I: Ajoute commentaire d'erreur
        C->>I: Ajoute label 'invalid'
    end
```

1. L'utilisateur crée une issue avec le template "Initialize Community"
2. Le workflow `community-bot.yml` est déclenché
3. Le script :
   - Valide le format du nom de la communauté
   - Crée la structure de dossiers
   - Initialise les fichiers (README.md, events.json)
   - Configure Meetup si spécifié
4. Une PR est créée pour review

Pour le reste des modifications, il convient de faire soi-même une PR pour modifier le dossier et les fichiers de la communauté.

**Déclencheurs** :
- Création d'issue avec le template communauté

### 3. Ajout d'événements via Issues

Lorsque les évènements ne sont pas synchronisés automatiquement (meetup uniquement supporté pour le moment), on peut en ajouter manuellement comme cela :

1. L'utilisateur crée une issue avec le template "Add Event"
2. Le workflow `event-bot.yml` est déclenché
3. Le script vérifie les événements similaires avec `EventMatcher`
4. Si l'événement est unique, il est ajouté au fichier events.json
5. Une PR est créée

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

### 4. Génération iCal et mise à jour README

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

## Structure du projet

```
project/
├── .github/
│   ├── workflows/
│   │   ├── sync-events.yml
│   │   ├── event-bot.yml
│   │   ├── community-bot.yml
│   │   └── deploy-site.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── event.yml
│   │   └── community.yml
│   └── scripts/
│       ├── utils/
│       │   ├── __init__.py
│       │   ├── event_matcher.py
│       │   └── issue_parser.py
│       ├── sync_events.py
│       ├── process_event_issue.py
│       ├── process_community_issue.py
│       ├── generate_global_events.py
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

## Structure d'un README

```markdown
# Nom de la communauté

|                                |     |
| ------------------------------ | --- |
| ✉️ Contact 1                    |     |
| ✉️ Contact 2                    |     |
| 🌐 Site web                    | URL |
| 👥 Meetup                      | URL |
| 💼 LinkedIn                    | URL |
| 🐘 Mastodon                    | URL |
| ☁️ Bluesky                      | URL |
| 🐦 X/Twitter                   | URL |

Description de la communauté...

<!-- EVENTS:START -->
<!-- EVENTS:END -->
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

## Composants utils

### Parsers communs (`issue_parser.py`)

Le projet utilise un parser commun pour traiter les issues d'événements et de communautés.
Les champs sont définis dans des mappings :

```python
FIELD_MAPPINGS = {
    'event': {
        'Event Title': 'event_title',
        'Event Date': 'event_date',
        'Event URL': 'event_url',
        # ...
    },
    'community': {
        'Community name (as folder name)': 'community_name',
        'Display name': 'display_name',
        'Contact persons': 'contact_persons',
        # ...
    }
}
```

Cette structure permet :
- Une correspondance directe entre les libellés et les noms de champs
- Une validation implicite des champs
- Une gestion particulière des champs spéciaux (description, markdown)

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

## Contribuer

### Ajouter une communauté
1. Créer une issue avec le template "Initialize Community"
2. Remplir tous les champs requis
3. Attendre la création de la PR
4. Review par un pair et merge de la PR

### Ajouter un événement
1. Créer une issue avec le template "Add Event"
2. Remplir tous les champs requis
3. Attendre la création de la PR
4. Review (idéalement par un autre membre de la commu) et merge de la PR

### Modifier une communauté
1. Forker le repository
2. Créer une branche
3. Modifier les fichiers nécessaires
4. Créer une PR

## FAQ

- **Q: Pourquoi mon événement n'apparaît pas dans le calendrier ?**
  R: Vérifier que la PR a bien été mergée et que le workflow de génération s'est bien exécuté.

- **Q: Comment modifier les informations d'une communauté ?**
  R: Créer une PR modifiant directement les fichiers dans le dossier de la communauté.

- **Q: Pourquoi la synchronisation Meetup ne fonctionne pas ?**
  R: Vérifier le format de l'URL dans events_src.json et les permissions d'accès à l'API.