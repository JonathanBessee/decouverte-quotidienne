# tmux, le multiplexeur de terminal

> Mardi 1 décembre 2026 · Outils · Semaine 49

## En 5 lignes
tmux (terminal multiplexer) est un outil en ligne de commande qui permet de faire tourner plusieurs terminaux à l'intérieur d'une seule fenêtre, organisés en sessions, fenêtres et volets (panneaux). Sa fonctionnalité la plus précieuse est la persistance de session : une session tmux continue de tourner en arrière-plan même après avoir fermé la fenêtre de terminal ou s'être déconnecté en SSH, et on peut s'y « rattacher » (attach) plus tard exactement où on l'avait laissée — processus en cours compris. On peut aussi diviser une fenêtre en plusieurs volets pour voir plusieurs terminaux côte à côte (par exemple, du code dans un volet et les logs qui défilent dans un autre), et nommer/organiser plusieurs fenêtres au sein d'une même session comme des onglets.

## Pourquoi c'est utile
Sur un serveur distant accessible en SSH, une connexion coupée tue normalement tout ce qui tournait dans le terminal ; avec tmux, on lance une session, on démarre une tâche longue (un script, une compilation, un téléchargement), on se détache (`Ctrl+b` puis `d`), on ferme sa connexion SSH sans rien perdre, et on retrouve tout intact en se reconnectant plus tard avec `tmux attach`. C'est aussi un gain d'organisation au quotidien, même en local : plusieurs volets dans une même fenêtre évitent de jongler entre dix fenêtres de terminal différentes.

## Ressources
- 🎬 [You need to learn tmux RIGHT NOW!!](https://www.youtube.com/watch?v=nTqu6w2wc68) — NetworkChuck (EN), ~18 min
- 📰 [Tmux : le guide complet pour gérer vos terminaux sous Linux](https://www.it-connect.fr/attacher-et-detacher-un-terminal-virtuel-avec-tmux/) — IT-Connect.fr, ~9 min de lecture
- 🔗 [Comment utiliser tmux pour le multitâche dans le terminal (avec cheatsheet)](https://www.hostinger.com/fr/tutoriels/comment-utiliser-tmux-plus-cheatsheet) — Hostinger, ~6 min de lecture

## Exemple ou mini-exercice
Lance une session nommée, démarre une fausse tâche longue, détache-toi, puis rattache-toi :
```bash
tmux new -s demo
# dans la session : lance une commande longue
ping anthropic.com
# détache-toi sans tuer la commande : Ctrl+b puis d

# plus tard, ou depuis une autre connexion SSH :
tmux attach -t demo
# le ping tourne toujours, comme si tu n'étais jamais parti
```
Essaie ensuite de diviser la fenêtre en deux volets avec `Ctrl+b` puis `%` (vertical) ou `Ctrl+b` puis `"` (horizontal), et navigue entre les volets avec `Ctrl+b` puis une flèche directionnelle.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
