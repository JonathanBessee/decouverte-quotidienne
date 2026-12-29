# watchexec, relancer une commande à chaque modification de fichier

> Mardi 29 décembre 2026 · Outils · Semaine 53

## En 5 lignes
watchexec est un outil en ligne de commande écrit en Rust qui surveille un ensemble de fichiers et relance automatiquement une commande donnée dès qu'un changement est détecté dans ce qu'il surveille. Plutôt que d'écrire soi-même une boucle de surveillance manuelle, ou de configurer un outil de build complexe juste pour obtenir ce comportement, une seule commande suffit : `watchexec -- <ma commande>` surveille le dossier courant et relance `<ma commande>` à chaque modification de fichier détectée. L'outil permet aussi de filtrer les fichiers surveillés par extension, d'ignorer certains dossiers (comme `node_modules` ou `.git`), et de redémarrer un processus déjà en cours plutôt que d'en lancer un nouveau en parallèle (utile pour un serveur de développement, par exemple).

## Pourquoi c'est utile
Sans un tel outil, il faut soit relancer manuellement une commande à chaque modification de code (répétitif et source d'oublis), soit dépendre d'une fonctionnalité de rechargement automatique spécifique à chaque framework ou langage (qui n'existe pas toujours, ou se comporte différemment d'un projet à l'autre) ; watchexec fonctionne avec absolument n'importe quelle commande, dans n'importe quel langage, ce qui en fait un outil générique utilisable aussi bien pour relancer des tests, redémarrer un serveur, ou reconstruire un fichier de sortie à chaque sauvegarde.

## Ressources
- 📰 [watchexec](https://github.com/watchexec/watchexec) — dépôt GitHub officiel (EN), ~9 min de lecture
- 📰 [Watchexec - Automatisez vos tâches de développement](https://korben.info/watchexec.html) — Korben.info, ~4 min de lecture
- 🔗 [Watchexec cheatsheet](https://devhints.io/watchexec) — devhints.io (EN), ~3 min de lecture

## Exemple ou mini-exercice
Relance automatiquement un serveur Python à chaque modification d'un fichier source :
```bash
# Surveille tous les fichiers .py du dossier courant,
# redémarre le serveur à chaque sauvegarde (-r pour "restart")
watchexec -r -e py -- python server.py
```
Essaie aussi de relancer automatiquement une suite de tests à chaque modification de code :
```bash
watchexec -e py -- pytest
```
Modifie n'importe quel fichier `.py` dans le dossier pendant que cette commande tourne, et observe que `pytest` se relance de lui-même, sans qu'il soit nécessaire de retaper la commande à chaque fois.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
