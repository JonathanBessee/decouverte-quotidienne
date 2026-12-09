# mise, le gestionnaire de versions moderne

> Mercredi 9 décembre 2026 · Éditeurs & environnements de dev · Semaine 50

## En 5 lignes
mise (anciennement nommé rtx) est un gestionnaire de versions d'outils de développement écrit en Rust, pensé comme une alternative plus rapide et plus moderne à asdf, déjà traité dans une fiche précédente de ce carnet. Comme asdf, il permet d'installer et de faire coexister plusieurs versions d'un même langage ou outil (Node.js, Python, Ruby, Terraform...) et de spécifier, projet par projet, dans un fichier `.mise.toml`, quelle version utiliser automatiquement en entrant dans le dossier. Mais mise va plus loin que la simple gestion de versions : il intègre aussi un gestionnaire de tâches (task runner) pour définir des commandes réutilisables par projet, et peut gérer des variables d'environnement spécifiques à chaque projet — deux fonctionnalités qu'asdf ne propose pas nativement et qui nécessitaient auparavant des outils séparés (comme direnv pour les variables d'environnement).

## Pourquoi c'est utile
Écrit en Rust plutôt qu'en pur shell comme l'était longtemps asdf, mise est nettement plus rapide à l'exécution (particulièrement sensible sur les shells qui chargent de nombreux plugins à chaque ouverture de terminal) ; en centralisant versions d'outils, tâches de projet et variables d'environnement dans un seul fichier de configuration, il réduit aussi le nombre d'outils distincts qu'une équipe doit installer et maintenir pour reproduire un environnement de développement cohérent entre plusieurs machines.

## Ressources
- 📰 [Getting Started](https://mise.jdx.dev/getting-started.html) — documentation officielle mise (EN), ~8 min de lecture
- 📰 [Getting Started with Mise](https://betterstack.com/community/guides/scaling-nodejs/mise-explained/) — Stanley Ulili, Better Stack (EN), ~10 min de lecture
- 🔗 [jdx/mise](https://github.com/jdx/mise) — dépôt GitHub officiel (EN), ~8 min de lecture (voir aussi la page [Comparison to asdf](https://mise.jdx.dev/dev-tools/comparison-to-asdf.html) de la documentation)

## Exemple ou mini-exercice
Configure deux versions différentes de Node.js pour deux projets distincts :
```bash
# Installation de mise
curl https://mise.run | sh

# Dans le dossier du projet A
mise use node@20
# crée un fichier .mise.toml avec [tools] node = "20"

# Dans le dossier du projet B
mise use node@18

# En entrant dans chaque dossier, mise active automatiquement
# la bonne version de Node.js — plus besoin de nvm use à chaque fois
```
Essaie ensuite d'ajouter une tâche personnalisée dans `.mise.toml` :
```toml
[tasks.build]
run = "npm run build"
```
et lance-la simplement avec `mise run build`, sans avoir besoin d'un second outil de task runner.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
