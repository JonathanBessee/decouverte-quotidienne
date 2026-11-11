# Starship, un prompt de shell multiplateforme

> Mercredi 11 novembre 2026 · Éditeurs & environnements de dev · Semaine 46

## En 5 lignes
Starship est un prompt de ligne de commande personnalisable, écrit en Rust, compatible avec bash, zsh, fish, PowerShell et la plupart des shells courants. Plutôt que d'afficher un simple chemin et un symbole, il affiche contextuellement des informations utiles selon le dossier où tu te trouves : la branche et le statut Git (modifications en attente, commits en avance/retard), la version du langage détecté dans le projet courant (Node.js, Python, Rust...), la durée d'exécution de la dernière commande si elle a été longue, ou encore un indicateur visuel quand la dernière commande a échoué. Toute sa configuration se fait via un unique fichier TOML, ce qui permet d'activer, désactiver ou réorganiser chaque module affiché sans toucher à aucun script shell.

## Pourquoi c'est utile
Dès que tu navigues entre plusieurs projets utilisant des langages ou outils différents, Starship t'évite de devoir taper `git status` ou vérifier manuellement la version de Node.js active : toutes ces informations contextuelles apparaissent automatiquement dans ton prompt, identiques quel que soit le shell que tu utilises (utile si tu passes de bash sur un serveur à fish sur ta machine locale, par exemple).

## Ressources
- 📰 [Starship: Open-Source Customizable Prompt for Any Shell](https://itsfoss.com/starship) — It's FOSS (EN), ~8 min de lecture
- 🔗 [starship/starship](https://github.com/starship/starship) — dépôt GitHub officiel (EN), ~10 min de lecture
- 🔗 [Make Your Terminal Better with Starship](https://dev.to/souhailsegni/make-your-terminal-better-with-starship-4igk) — Souhail Segni, DEV Community (EN), ~9 min de lecture

## Exemple ou mini-exercice
Installe Starship (`curl -sS https://starship.rs/install.sh | sh`, ou via ton gestionnaire de paquets), puis ajoute à ton fichier de configuration shell :
```bash
eval "$(starship init bash)"   # ou zsh, fish, etc.
```
Crée ensuite un fichier `~/.config/starship.toml` minimal pour personnaliser l'affichage :
```toml
[git_status]
ahead = "⇡${count}"
behind = "⇣${count}"

[cmd_duration]
min_time = 2000
format = "took [$duration]($style) "
```
Ouvre un nouveau terminal dans un dépôt Git où tu as des commits non poussés, puis lance une commande qui prend plus de 2 secondes (`sleep 3`) : observe comment le prompt affiche à la fois le nombre de commits en avance et la durée d'exécution, sans qu'aucune de ces informations n'ait eu besoin d'être demandée explicitement.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
