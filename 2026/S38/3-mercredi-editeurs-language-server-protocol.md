# Le Language Server Protocol (LSP)

> Mercredi 16 septembre 2026 · Éditeurs & environnements de dev · Semaine 38

## En 5 lignes
Avant 2016, chaque éditeur de code devait réimplémenter lui-même l'autocomplétion, la navigation vers une définition ou la détection d'erreurs pour chaque langage : un problème « N éditeurs × M langages » qui obligeait à multiplier les plugins spécifiques. Microsoft a résolu ce problème en créant, pour VS Code, le Language Server Protocol : un protocole standard basé sur JSON-RPC qui définit comment un éditeur (le « client ») dialogue avec un processus séparé (le « serveur de langage ») qui, lui, comprend vraiment le langage. Résultat : les auteurs d'un langage n'écrivent qu'un seul serveur LSP, que n'importe quel éditeur compatible (VS Code, Neovim, Emacs, Sublime Text, une bonne partie de l'écosystème JetBrains…) peut ensuite utiliser tel quel. C'est ce qui explique que des langages récents ou de niche obtiennent aujourd'hui une vraie expérience IDE (complétion, diagnostics, refactoring) dans n'importe quel éditeur, sans que chaque éditeur ait eu à coder ce support lui-même. Le protocole a depuis essaimé au-delà de VS Code et est devenu un standard de facto de l'outillage moderne.

## Pourquoi c'est utile
Comprendre le LSP explique pourquoi un problème d'autocomplétion ou de lint dans ton éditeur vient presque toujours du serveur de langage (à redémarrer, reconfigurer ou réinstaller) et non de l'éditeur lui-même — un réflexe de debug qui fait gagner un temps précieux.

## Ressources
- 🎬 [LSP Explained (in 5 Minutes)](https://www.youtube.com/watch?v=LaS32vctfOY) — YouTube (EN), ~5 min
- 📰 [Official page for Language Server Protocol — Overview](https://microsoft.github.io/language-server-protocol/overviews/lsp/overview/) — Microsoft (EN), ~10 min de lecture
- 🔗 [langserver.org](https://langserver.org/) — annuaire des serveurs LSP disponibles par langage (EN), ~5 min

## Exemple ou mini-exercice
Dans Neovim, lance `:LspInfo` (ou, sous VS Code, ouvre le panneau « Output » et sélectionne l'extension de ton langage) pour voir quel serveur LSP tourne réellement derrière les fonctionnalités de ton éditeur en ce moment.

## Mes 3 points retenus
1. Development Tool (editeur) VS. language server (regles de syntaxes, etc...)
2. Ils echangent leurs fonctionnalites (go to definition, etc...) via capabilities
3. Necessite toute la codebase sur le disque contrairement au LSIF. c'est le devtool qui gere l'integration du langserv

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
