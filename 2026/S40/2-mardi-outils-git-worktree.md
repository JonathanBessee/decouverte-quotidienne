# git worktree, plusieurs dossiers de travail pour un seul dépôt

> Mardi 29 septembre 2026 · Outils · Semaine 40

## En 5 lignes
Le réflexe habituel pour changer de branche est `git checkout` ou `git switch`, mais cela impose de tout committer ou stasher en cours de route avant de basculer — impossible de travailler sur deux branches en parallèle dans le même dossier. `git worktree` résout ce problème : il crée un dossier de travail supplémentaire, séparé physiquement, mais rattaché au même dépôt Git (aucune duplication de l'historique, tous les worktrees partagent le même `.git`). Chaque dossier pointe vers sa propre branche et reste totalement indépendant des autres : tu peux avoir ta branche principale ouverte dans un dossier, un correctif urgent en cours dans un second, et une expérimentation dans un troisième, chacun avec son propre état de fichiers, sans jamais interrompre ton travail en cours pour changer de contexte. C'est aussi devenu une technique très utilisée récemment pour faire tourner plusieurs agents de codage IA en parallèle sur un même projet, chacun isolé dans son propre worktree.

## Pourquoi c'est utile
Fini le réflexe `git stash` suivi d'un `git checkout` risqué en plein milieu d'un travail non terminé pour aller corriger un bug urgent sur une autre branche : un second worktree permet de traiter l'urgence dans un dossier séparé pendant que le premier reste intact, exactement comme il était.

## Ressources
- 📰 [Git Worktree Comme Un Chef](https://www.metal3d.org/blog/2026/git-worktree-comme-un-chef/) — Metal3d (FR), ~10 min de lecture
- 📰 [Git Worktree : comment travailler sur 2 branches en même temps](https://www.younup.fr/blog/git-worktree-comment-travailler-sur-2-branches-en-meme-temps) — Younup (FR), ~8 min de lecture
- 🔗 [git-worktree](https://git-scm.com/docs/git-worktree) — Documentation officielle Git (EN), ~10 min

## Exemple ou mini-exercice
```bash
git worktree add ../mon-projet-hotfix hotfix/bug-urgent
# un nouveau dossier ../mon-projet-hotfix apparaît, déjà sur la branche hotfix/bug-urgent
cd ../mon-projet-hotfix
# corrige, commit, push — pendant que ton dossier principal reste inchangé
git worktree list       # voir tous les worktrees actifs
git worktree remove ../mon-projet-hotfix   # une fois terminé
```
Crée un second worktree pour une branche existante de ton projet actuel, modifie un fichier dans chacun des deux dossiers, et vérifie qu'ils n'interfèrent jamais l'un avec l'autre.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
