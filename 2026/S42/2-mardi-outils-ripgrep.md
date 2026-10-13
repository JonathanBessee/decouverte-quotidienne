# ripgrep (rg)

> Mardi 13 octobre 2026 · Outils · Semaine 42

## En 5 lignes
ripgrep (commande `rg`) est un outil de recherche de texte en ligne de commande, pensé comme un remplacement de `grep` à la fois beaucoup plus rapide et plus pratique au quotidien. Écrit en Rust par Andrew Gallant, il respecte automatiquement les règles de `.gitignore` (il ne fouille donc jamais dans `node_modules/` ou `.git/` sans qu'on ait à l'exclure soi-même), détecte automatiquement les fichiers binaires pour les ignorer, et parcourt récursivement les dossiers par défaut sans option supplémentaire. Ses benchmarks officiels le montrent systématiquement plus rapide que `grep`, `ack`, `ag` (The Silver Searcher) et `git grep` sur de gros dépôts, notamment grâce à un moteur d'expressions régulières optimisé et à une parallélisation intelligente de la recherche sur plusieurs fichiers.

## Pourquoi c'est utile
Dès que tu cherches une chaîne de caractères ou un pattern dans un gros projet (des milliers de fichiers), `rg` évite le piège classique de `grep -r` qui remonte des centaines de faux résultats depuis des dossiers de dépendances ou de build — et le fait nettement plus vite.

## Ressources
- 🎬 [Commande Linux: "rg" (ripgrep)](https://www.youtube.com/watch?v=heXXGBGY2GI) — démo pratique (FR), ~8 min
- 📰 [ripgrep — GUIDE.md](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md) — guide utilisateur officiel, dépôt GitHub BurntSushi (EN), ~15 min de lecture
- 🔗 [ripgrep is faster than {grep, ag, git grep, ucg, pt, sift}](https://burntsushi.net/ripgrep/) — Andrew Gallant (EN), ~10 min de lecture, benchmarks détaillés de l'auteur

## Exemple ou mini-exercice
Remplace cette recherche classique, polluée par les dépendances et lente sur un gros projet :
```bash
grep -r "TODO" .
```
par :
```bash
rg "TODO"
```
Puis explore quelques options utiles : `rg -i "todo"` (insensible à la casse), `rg --type js "TODO"` (uniquement les fichiers JavaScript), et `rg -l "TODO"` (liste uniquement les noms de fichiers concernés, sans les lignes). Compare le temps d'exécution avec `grep -r` sur un dépôt contenant un `node_modules/` volumineux.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
