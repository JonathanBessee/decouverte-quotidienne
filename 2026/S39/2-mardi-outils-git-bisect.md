# git bisect, la recherche dichotomique d'un bug

> Mardi 22 septembre 2026 · Outils · Semaine 39

## En 5 lignes
Quand un bug apparaît quelque part dans un historique de centaines de commits et que tu ne sais pas lequel l'a introduit, tester chaque commit un par un serait interminable. `git bisect` automatise une recherche dichotomique : tu indiques un commit « bon » (sans le bug) et un commit « mauvais » (avec le bug), et Git te place automatiquement sur le commit situé exactement au milieu de cet intervalle. Tu testes, tu réponds `git bisect good` ou `git bisect bad`, et Git réduit la zone de recherche de moitié à chaque itération — sur 1000 commits, une dizaine de tests suffisent à isoler le coupable (log₂ 1000 ≈ 10). Encore mieux, `git bisect run` permet d'automatiser entièrement le processus en lui passant un script ou une commande de test (par exemple `npm test`) : Git exécute alors toute la recherche seul et affiche directement le commit fautif.

## Pourquoi c'est utile
Face à une régression apparue « on ne sait pas quand » dans un vieux projet, `git bisect` transforme une chasse au bug potentiellement interminable en une poignée de tests ciblés, souvent en quelques minutes plutôt qu'en heures de lecture de diff.

## Ressources
- 🎬 [Git bisect is insanely good (and so easy)](https://www.youtube.com/watch?v=Q-kqm0AgJZ8) — YouTube (EN), ~8 min
- 📰 [Git bisect : le chasseur de bugs !](https://cecile.dev/blog/article/git-bisect-fr/) — Cécile Fécherolle (FR), ~10 min de lecture
- 🔗 [bisect](https://comprendre-git.com/fr/glossaire/commande/bisect/) — Comprendre Git (FR), référence rapide, ~5 min

## Exemple ou mini-exercice
Dans un dépôt Git existant où tu connais un ancien commit sain :
```bash
git bisect start
git bisect bad                  # le commit actuel (HEAD) contient le bug
git bisect good <hash-ancien>   # ce commit-là était sain
# Git te place sur un commit intermédiaire : teste, puis :
git bisect good   # ou
git bisect bad
# répète jusqu'à ce que Git annonce le commit fautif
git bisect reset  # pour revenir à ton état de départ
```

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [x] 💛 Favori
