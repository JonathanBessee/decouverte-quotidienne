# delta, le pager Git avec coloration syntaxique

> Mardi 15 décembre 2026 · Outils · Semaine 51

## En 5 lignes
delta (aussi appelé git-delta) est un outil en ligne de commande écrit en Rust qui remplace l'affichage brut et peu lisible de `git diff` par une présentation bien plus claire : coloration syntaxique du code selon le langage détecté, numéros de ligne affichés de part et d'autre, mise en évidence précise des mots modifiés à l'intérieur d'une ligne (et pas seulement de la ligne entière), et une option d'affichage en côte-à-côte qui place l'ancienne et la nouvelle version du code dans deux colonnes séparées. Il s'installe comme simple « pager » Git : une fois configuré dans `~/.gitconfig`, toutes les commandes `git diff`, `git show` et `git log -p` passent automatiquement par lui sans changer la moindre habitude de travail.

## Pourquoi c'est utile
Lire un diff brut dans un terminal sans coloration syntaxique oblige à reconstruire mentalement la structure du code à partir de simples signes `+` et `-` ; avec delta, les changements syntaxiquement significatifs (un nom de variable modifié, une parenthèse ajoutée) sautent immédiatement aux yeux grâce à la coloration au niveau du mot, ce qui accélère sensiblement la relecture de ses propres changements avant un commit, ou la revue du code d'un collègue directement dans le terminal.

## Ressources
- 🎬 [Awesome Git Diffs with Delta, fzf and a Little Shell Scripting](https://nickjanetakis.com/blog/awesome-git-diffs-with-delta-fzf-and-a-little-shell-scripting) — Nick Janetakis (EN), ~9 min
- 📰 [dandavison/delta](https://github.com/dandavison/delta) — Dan Davison, dépôt GitHub officiel (EN), ~8 min de lecture
- 🔗 [Delta: A new git diff tool to rock your productivity](https://dev.to/cloudx/delta-a-new-git-diff-tool-to-rock-your-productivity-2773) — Axel Navarro, DEV Community (EN), ~5 min de lecture

## Exemple ou mini-exercice
Installe delta et configure-le comme pager par défaut pour Git :
```bash
# installation (exemple via cargo, ou le gestionnaire de paquets de ton système)
cargo install git-delta

git config --global core.pager delta
git config --global interactive.diffFilter "delta --color-only"
git config --global delta.navigate true
git config --global delta.side-by-side true
```
Lance ensuite `git diff` sur un fichier modifié localement : la sortie s'affiche maintenant en deux colonnes colorées plutôt qu'en texte brut. Essaie aussi `git log -p -1` sur un ancien commit pour voir le même traitement appliqué à l'historique.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
