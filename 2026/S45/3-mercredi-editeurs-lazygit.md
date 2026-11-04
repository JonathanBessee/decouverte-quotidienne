# lazygit, une interface TUI pour Git

> Mercredi 4 novembre 2026 · Éditeurs & environnements de dev · Semaine 45

## En 5 lignes
lazygit est un outil en ligne de commande écrit en Go par Jesse Duffield, qui propose une interface texte interactive (TUI) pour piloter Git sans jamais quitter le terminal. Plutôt que de taper des commandes `git status`, `git add`, `git commit` ou `git rebase -i` une par une, lazygit affiche en permanence plusieurs panneaux (fichiers modifiés, branches, commits, stash, diff) que l'on parcourt et manipule entièrement au clavier, avec des actions à une touche pour stager un fichier, créer un commit, changer de branche ou lancer un rebase interactif visuel. C'est un compromis entre la rapidité du terminal et la lisibilité d'une interface graphique, utilisable directement dans un terminal distant (SSH) ou intégré à un éditeur comme Neovim ou VS Code.

## Pourquoi c'est utile
Dès que tu passes du temps à enchaîner des commandes Git basiques pour juste consulter l'état du dépôt, stager des fichiers un par un, ou visualiser un historique de commits, lazygit te fait gagner un temps considérable en affichant tout cet état en permanence et en te permettant d'agir en une touche — en particulier pour un rebase interactif, où réordonner ou fusionner des commits devient une manipulation visuelle plutôt qu'une édition manuelle de fichier texte.

## Ressources
- 🎬 [Video Tutorial](https://youtu.be/VDXvbHZYeKY) — tutoriel vidéo officiel référencé dans le README de lazygit (EN), quelques minutes
- 🔗 [jesseduffield/lazygit](https://github.com/jesseduffield/lazygit) — dépôt GitHub officiel, Jesse Duffield (EN), ~10 min de lecture
- 📰 [gitui vs lazygit in 2026: Benchmarked on 82K Commits](https://www.heyuan110.com/posts/ai/2026-09-02-gitui-vs-lazygit/) — comparatif de performance entre lazygit, gitui et tig (EN), ~10 min de lecture

## Exemple ou mini-exercice
Installe lazygit (`brew install lazygit`, ou via ton gestionnaire de paquets), puis lance-le simplement dans un dépôt Git existant :
```bash
cd mon-projet-git
lazygit
```
Essaie les actions suivantes uniquement au clavier, sans taper aucune commande git : stager un fichier modifié avec la touche `espace`, créer un commit avec `c`, basculer entre tes branches avec les flèches dans le panneau branches, puis lance un rebase interactif sur les 3 derniers commits avec `r` pour observer comment lazygit transforme `git rebase -i HEAD~3` en une liste de commits que tu peux réordonner directement avec les touches `ctrl+j`/`ctrl+k`.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
