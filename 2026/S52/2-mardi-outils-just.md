# just, le lanceur de tâches en ligne de commande

> Mardi 22 décembre 2026 · Outils · Semaine 52

## En 5 lignes
just est un lanceur de tâches (command runner) en ligne de commande, souvent présenté comme une alternative moderne et plus simple à make pour définir des raccourcis vers les commandes fréquemment utilisées dans un projet : lancer les tests, construire le projet, vérifier le style du code, déployer une nouvelle version. Les commandes se déclarent dans un fichier `justfile`, avec une syntaxe nettement plus lisible que celle des Makefiles classiques : pas besoin de respecter des tabulations strictes (une source fréquente d'erreurs frustrantes avec make), gestion naturelle des arguments passés en ligne de commande, et affichage automatique de la liste de toutes les commandes disponibles avec une simple commande `just --list`, sans avoir besoin de maintenir cette liste à jour manuellement dans un commentaire.

## Pourquoi c'est utile
Make reste conçu avant tout comme un outil de construction logicielle basé sur des dépendances de fichiers, ce qui rend sa syntaxe mal adaptée quand on veut simplement définir des raccourcis pratiques (lancer un serveur de développement, nettoyer des fichiers temporaires) ; just est pensé dès le départ pour ce cas d'usage précis, ce qui rend les fichiers de configuration plus courts, plus lisibles, et moins sujets aux erreurs subtiles liées aux tabulations ou aux particularités historiques de make.

## Ressources
- 📰 [Just Programmer's Manual](https://just.systems/man/en/) — documentation officielle, Casey Rodarmor (EN), ~25 min de lecture
- 🔗 [casey/just](https://github.com/casey/just) — dépôt GitHub officiel (EN), ~15 min de lecture
- 📰 [Just - Un outil puissant pour lancer les commandes de vos projets](https://korben.info/just-commandes-projets-makefile.html) — Korben.info, ~2 min de lecture

## Exemple ou mini-exercice
Un `justfile` simple pour un projet de développement web :
```makefile
# justfile

# Affiche la liste des commandes disponibles (recette par défaut)
default:
    just --list

# Lance les tests
test:
    npm test

# Construit le projet
build:
    npm run build

# Lance un serveur de développement sur un port donné (argument avec valeur par défaut)
serveur port="3000":
    npm run dev -- --port {{port}}
```
Avec ce fichier, `just` seul affiche la liste des commandes, `just test` lance les tests, et `just serveur 8080` lance le serveur sur le port 8080 au lieu du port 3000 par défaut. Essaie d'ajouter une recette `deploy` qui enchaîne d'abord `test`, puis `build`, en appelant ces deux autres recettes comme des dépendances.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
