# Zellij, une alternative moderne à tmux

> Mercredi 21 octobre 2026 · Éditeurs & environnements de dev · Semaine 43

## En 5 lignes
Zellij est un multiplexeur de terminal écrit en Rust, qui reprend les concepts fondamentaux de tmux (panes pour diviser l'écran, tabs pour organiser plusieurs vues, sessions persistantes qui survivent à la fermeture du terminal) tout en les rendant beaucoup plus découvrables pour un nouvel utilisateur. Là où tmux affiche un écran vide et nécessite de mémoriser des raccourcis clavier avant de pouvoir faire quoi que ce soit d'utile, Zellij affiche en permanence, en bas de l'écran, les raccourcis disponibles dans le contexte courant (un pane, un onglet, le mode de redimensionnement...), ce qui élimine une grande partie de la courbe d'apprentissage initiale. Zellij propose aussi en natif des fonctionnalités que tmux nécessite de configurer manuellement ou via des plugins tiers, comme le partage de session en lecture seule avec d'autres utilisateurs, ou un système de « layouts » déclaratifs en YAML pour définir des agencements d'écran réutilisables.

## Pourquoi c'est utile
Si tu veux les bénéfices d'un multiplexeur de terminal (sessions persistantes, plusieurs panes organisés) sans passer par la phase frustrante de devoir mémoriser des dizaines de raccourcis tmux avant d'être productif, Zellij te montre directement à l'écran ce que tu peux faire à chaque instant.

## Ressources
- 🎬 [Is Zellij the PERFECT Multiplexer? // Tmux Getting Dethroned!](https://www.youtube.com/watch?v=BjfMWqy1hnw) — YouTube (EN), ~12 min
- 📘 [Zellij User Guide – Introduction](https://zellij.dev/documentation/) — documentation officielle, zellij.dev (EN), ~10 min de lecture
- 🔗 [zellij-org/zellij](https://github.com/zellij-org/zellij) — dépôt GitHub officiel (EN), ~10 min de lecture

## Exemple ou mini-exercice
Installe Zellij et lance ta première session :
```bash
zellij
```
Explore la barre d'aide affichée en bas de l'écran pour découvrir les raccourcis disponibles, puis :
1. Crée un nouveau pane vertical (`Ctrl+p` puis `n`)
2. Ouvre un nouvel onglet (`Ctrl+t` puis `n`)
3. Détache-toi de la session sans la fermer (`Ctrl+o` puis `d`)

Reconnecte-toi ensuite avec `zellij attach` et vérifie que tes panes et onglets sont toujours là, exactement comme tu les avais laissés.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
