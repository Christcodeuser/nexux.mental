# NEXUS MENTAL

Jeu de déduction à deux rôles — **Mentor** et **Joueur** — dans une interface terminal noir & vert.

## Concept

Le **Mentor** choisit un nombre secret entre 1 et 1000.  
Le **Joueur** doit le trouver en demandant des indices et en proposant des nombres.

## Fonctionnalités

- Interface double rôle sur la même page (bascule Mentor / Joueur)
- Système d'indices progressifs (parité, zone, somme des chiffres, nombre premier…)
- Persistance de la partie via `localStorage` (rechargement de page sans perte)
- Synchronisation entre onglets du même navigateur
- Raccourcis clavier : `Enter` pour valider, `Ctrl+Shift+M` / `Ctrl+Shift+J` pour basculer

## Structure


NEXUS GAME/
├── index.html      # Structure HTML, point d'entrée
├── style.css       # Design system noir & vert (Montserrat)
├── storage.js      # Module persistance (localStorage)
├── game.js         # Logique métier (indices, propositions, état)
├── ui.js           # Interface utilisateur et événements
├── .nojekyll       # Désactive Jekyll pour GitHub Pages
└── README.md       # Ce fichier


## Lancer en local

Aucune dépendance, aucun build nécessaire. Ouvre simplement `index.html` dans un navigateur.

Ou avec un serveur local :

```bash
# Python
python -m http.server 8000

# Node.js
npx serve .
```

Puis ouvre `http://localhost:8000` dans ton navigateur.

## Déploiement GitHub Pages

Voir les instructions dans le terminal ci-dessous, ou activer manuellement via :  
**Settings → Pages → Branch: main → / (root) → Save**

## Limitations connues

> Le `localStorage` est propre à chaque navigateur.  
> Le Mentor et le Joueur doivent être sur **le même appareil et le même navigateur** pour partager l'état de la partie.  
> Pour un usage multi-appareils, une base de données temps réel serait nécessaire (Firebase, Supabase…).

## Licence

Projet personnel — libre d'utilisation.
