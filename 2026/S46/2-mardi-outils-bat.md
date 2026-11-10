# bat, un remplaçant moderne de cat

> Mardi 10 novembre 2026 · Outils · Semaine 46

## En 5 lignes
bat est un outil en ligne de commande écrit en Rust par David Peter, qui se présente lui-même comme « un clone de `cat`, mais avec des ailes ». Comme `cat`, il affiche le contenu d'un fichier dans le terminal, mais il y ajoute ce que `cat` n'a jamais proposé : coloration syntaxique automatique selon le langage détecté (code, JSON, YAML, Markdown...), numéros de ligne, indicateurs en marge des lignes ajoutées ou modifiées par rapport au dernier commit Git, et pagination automatique intégrée (via `less`) pour les fichiers trop longs pour l'écran. Le résultat ressemble à ce qu'afficherait un éditeur de code, directement dans le terminal, sans jamais avoir à ouvrir un véritable éditeur pour une simple consultation.

## Pourquoi c'est utile
Dès que tu veux consulter rapidement le contenu d'un fichier de code depuis le terminal sans perdre le repère visuel qu'apporte la coloration syntaxique, ou voir immédiatement quelles lignes ont été modifiées depuis le dernier commit sans lancer `git diff`, bat remplace avantageusement `cat` pour tous tes usages de lecture — tu peux même l'aliaser directement sur `cat` pour en bénéficier partout, sans changer tes habitudes.

## Ressources
- 🎬 [Awesome Linux Tools: The bat Command](https://www.learnlinux.tv/?p=2418) — LearnLinuxTV (EN), ~16 min
- 🔗 [sharkdp/bat](https://github.com/sharkdp/bat) — dépôt GitHub officiel, David Peter (EN), ~12 min de lecture
- 📰 [Linux Bat Command – A Cat Clone With Syntax Highlighting And Git Integration](https://ostechnix.com/bat-a-cat-clone-with-syntax-highlighting-and-git-integration/) — OSTechnix (EN), ~8 min de lecture

## Exemple ou mini-exercice
Installe bat (`cargo install bat`, ou via ton gestionnaire de paquets — parfois sous le nom `batcat` sur Debian/Ubuntu), puis compare directement l'affichage d'un même fichier de code :
```bash
cat mon_fichier.py       # affichage brut, sans coloration
bat mon_fichier.py       # coloration syntaxique, numéros de ligne, marqueurs Git
```
Ajoute ensuite à ton fichier de configuration shell (`.bashrc` ou `.zshrc`) un alias pour en faire ton nouveau `cat` par défaut :
```bash
alias cat="bat --paging=never"
```
Modifie une ligne de ce fichier sans la committer, puis relance `bat mon_fichier.py` : observe le marqueur de modification qui apparaît en marge, à gauche du numéro de ligne modifiée.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
