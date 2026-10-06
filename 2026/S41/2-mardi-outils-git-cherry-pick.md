# git cherry-pick

> Mardi 6 octobre 2026 · Outils · Semaine 41

## En 5 lignes
`git cherry-pick` permet d'appliquer un commit précis d'une branche sur une autre, sans fusionner tout l'historique entre les deux. Concrètement, `git cherry-pick <hash-du-commit>` reproduit les modifications de ce commit, crée un nouveau commit (avec un nouveau hash) sur la branche courante, et laisse la branche d'origine intacte. C'est l'outil idéal quand un correctif urgent a été commité par erreur sur la mauvaise branche, ou quand on veut porter un hotfix précis vers une branche de release sans y apporter tout le reste du travail en cours sur `main`. En cas de conflit, Git s'arrête et laisse résoudre le conflit manuellement avant de poursuivre avec `git cherry-pick --continue`, exactement comme lors d'un rebase.

## Pourquoi c'est utile
Dès que tu dois récupérer un seul correctif précis depuis une autre branche (un bugfix critique commité sur `main` qu'il faut aussi appliquer sur une branche de release en production) sans vouloir fusionner ou rebaser l'intégralité de l'historique, cherry-pick te permet de ne prendre que ce commit, chirurgicalement.

## Ressources
- 🎬 [Git Tutorial #18: How to Use Git Cherry Pick to Move Commits](https://www.youtube.com/watch?v=WkCnqBhCy4o) — Learn Git with GitKraken (EN), ~8 min
- 📰 [git-cherry-pick](https://git-scm.com/docs/git-cherry-pick) — documentation officielle Git (EN), ~8 min de lecture
- 🔗 [Comment utiliser Git Cherry-Pick : avec des exemples pratiques](https://blog.openreplay.com/fr/comment-utiliser-git-cherry-pick/) — OpenReplay (FR), ~12 min de lecture (couvre aussi les pièges : conflits, duplication de commits avec un rebase ultérieur)

## Exemple ou mini-exercice
Un correctif urgent a été commité sur `main` (hash `a1b2c3d`) et doit aussi atterrir sur `release-2.4` sans y apporter le reste de `main` :
```bash
git checkout release-2.4
git cherry-pick a1b2c3d
# en cas de conflit :
#   résous les fichiers en conflit, puis :
git add .
git cherry-pick --continue
```
Vérifie ensuite avec `git log --oneline -3` que le commit apparaît bien sur `release-2.4` avec un nouveau hash, tout en restant également présent sur `main`.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
