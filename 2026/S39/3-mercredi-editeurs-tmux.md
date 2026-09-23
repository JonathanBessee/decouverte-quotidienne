# tmux, le multiplexeur de terminal

> Mercredi 23 septembre 2026 · Éditeurs & environnements de dev · Semaine 39

## En 5 lignes
tmux (Terminal MUltipleXer) transforme un seul terminal en plusieurs sessions, fenêtres et panneaux (panes) qu'on peut ouvrir, diviser et faire naviguer sans jamais ouvrir un nouvel onglet de terminal. Son vrai super-pouvoir, c'est la persistance : une session tmux tourne indépendamment du terminal qui l'a ouverte, donc si ta connexion SSH vers un serveur distant se coupe, ou si tu fermes ton émulateur de terminal par erreur, tous les processus en cours (un serveur de dev, un build long, une session Python) continuent de tourner. Il suffit de te reconnecter au serveur et de faire `tmux attach` pour retrouver exactement l'état où tu l'avais laissé, panneaux et scroll compris. On peut aussi diviser l'écran en plusieurs panes (verticalement ou horizontalement) pour voir par exemple les logs d'un côté et un éditeur de l'autre, le tout piloté au clavier sans jamais toucher la souris.

## Pourquoi c'est utile
Sur un serveur distant en particulier, tmux évite de perdre un travail en cours à cause d'une coupure réseau — une commande longue lancée dans une session tmux continue même si tu fermes ton ordinateur portable et te reconnectes le lendemain depuis un autre poste.

## Ressources
- 🎬 [Pourquoi je suis passé sur TMUX ?](https://www.youtube.com/watch?v=58RQDCwn2qI) — YouTube (FR), ~10 min
- 📰 [Utiliser tmux pour gérer ses sessions terminal](https://backtotheweb.fr/article/utiliser-tmux-gerer-sessions-terminal) — BacktotheWeb (FR), ~15 min de lecture
- 🔗 [tmux-tuto](https://github.com/Adrien-Evo/tmux-tuto) — GitHub, tutoriel et ressources en français, ~10 min

## Exemple ou mini-exercice
```bash
tmux new -s demo        # crée une session nommée "demo"
# lance une commande longue, ex. `sleep 300`
# détache-toi sans rien arrêter :
# raccourci Ctrl+b puis d
tmux attach -t demo     # plus tard, retrouve exactement la session
tmux ls                 # liste toutes les sessions actives
```
Lance une commande longue dans une session tmux, détache-toi, ferme ton terminal, puis rouvre-le et rattache-toi : observe que la commande a continué de tourner pendant tout ce temps.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
