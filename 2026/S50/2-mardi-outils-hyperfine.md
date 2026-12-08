# hyperfine, l'outil de benchmark en ligne de commande

> Mardi 8 décembre 2026 · Outils · Semaine 50

## En 5 lignes
hyperfine est un outil en ligne de commande, écrit en Rust, conçu pour mesurer précisément le temps d'exécution d'une commande shell. Plutôt que de se contenter d'un seul chronométrage approximatif (comme le ferait la commande `time`), hyperfine exécute la commande plusieurs fois de suite, calcule une moyenne et un écart-type statistiquement fiables, détecte et signale les valeurs aberrantes (par exemple un run anormalement lent dû à un cache froid), et peut même exécuter une commande de préchauffage avant de démarrer les vraies mesures. Il permet aussi de comparer directement plusieurs commandes entre elles pour savoir laquelle est réellement la plus rapide, avec un résultat exprimé en pourcentage de différence plutôt qu'en simples millisecondes brutes.

## Pourquoi c'est utile
Chronométrer une commande « à la main » avec `time` ne donne qu'une seule mesure, bruitée par l'état du cache disque, la charge du système au moment précis du test, ou un simple hasard d'ordonnancement ; hyperfine élimine ce bruit statistique et permet de répondre avec confiance à des questions concrètes comme « ripgrep est-il vraiment plus rapide que grep sur ce projet ? » ou « ce changement de code a-t-il réellement amélioré les performances, ou est-ce juste du bruit de mesure ? ».

## Ressources
- 📰 [hyperfine — A command-line benchmarking tool](https://github.com/sharkdp/hyperfine) — David Peter (sharkdp), dépôt GitHub officiel (EN), ~12 min de lecture
- 📰 [Mesurez les performances de votre code avec Hyperfine](https://korben.info/hyperfine-benchmark.html) — Korben, ~5 min de lecture
- 🔗 [Installing and Using Hyperfine on Linux](https://www.akamai.com/cloud/guides/installing-and-using-hyperfine-on-linux/) — Akamai / Linode, guide technique (EN), ~9 min de lecture

## Exemple ou mini-exercice
Compare les performances de deux outils de recherche de texte sur un même répertoire :
```bash
hyperfine --warmup 3 'grep -r "TODO" .' 'rg "TODO" .'
```
hyperfine exécute automatiquement chaque commande une dizaine de fois (après 3 runs de préchauffage ignorés), puis affiche un résumé du type :
```
Summary
  'rg "TODO" .' ran
    4.2 ± 0.3 times faster than 'grep -r "TODO" .'
```
Essaie ensuite d'ajouter l'option `--export-markdown resultats.md` pour exporter directement ce résumé dans un fichier, pratique pour documenter une optimisation dans une pull request.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
