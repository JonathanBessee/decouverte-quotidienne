# asdf — gestionnaire de versions multi-langages

> Mercredi 28 octobre 2026 · Éditeurs & environnements de dev · Semaine 44

## En 5 lignes
asdf est un gestionnaire de versions en ligne de commande qui remplace la collection d'outils spécifiques à chaque langage (nvm pour Node.js, rbenv pour Ruby, pyenv pour Python...) par un seul outil générique, basé sur un système de plugins. Une fois un plugin installé pour un langage donné (`asdf plugin add nodejs`), tu peux installer et basculer entre plusieurs versions de ce langage avec les mêmes commandes, quel que soit le langage concerné. La version utilisée dans chaque projet se configure via un simple fichier texte `.tool-versions` placé à la racine du dépôt, qui liste chaque outil et sa version exacte — ce fichier, commité dans le dépôt Git, garantit que tous les membres de l'équipe (et la CI) utilisent automatiquement les mêmes versions sans configuration manuelle.

## Pourquoi c'est utile
Dès que tu travailles sur plusieurs projets utilisant des langages ou des versions différentes (un projet Node 18, un autre Node 20, un projet Python 3.11 à côté d'un projet Ruby), asdf évite d'installer et de maintenir un gestionnaire de versions séparé pour chaque langage, avec sa propre syntaxe et ses propres bizarreries — un seul outil, une seule commande à retenir, pour tous les langages.

## Ressources
- 🎬 [ASDF: a version manager every software engineer should use in 2023](https://www.youtube.com/watch?v=4-tYwl12uyE) — YouTube (EN), ~12 min
- 📘 [Getting Started](https://asdf-vm.com/guide/getting-started.html) — documentation officielle, asdf-vm.com (EN), ~10 min de lecture
- 🔗 [Configuration](https://asdf-vm.com/manage/configuration.html) — documentation officielle sur le fichier `.tool-versions` (EN), ~6 min de lecture

## Exemple ou mini-exercice
Installe un plugin et deux versions différentes de Node.js :
```bash
asdf plugin add nodejs
asdf install nodejs 18.19.0
asdf install nodejs 20.11.0
```
Crée un fichier `.tool-versions` à la racine d'un projet pour y figer la version utilisée :
```
nodejs 20.11.0
```
Vérifie que `node --version` retourne automatiquement la bonne version dès que tu es dans ce dossier, puis déplace-toi dans un autre projet avec un `.tool-versions` différent et observe la version changer automatiquement, sans aucune commande supplémentaire.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
