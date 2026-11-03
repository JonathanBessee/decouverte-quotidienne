# zoxide, un remplaçant intelligent de cd

> Mardi 3 novembre 2026 · Outils · Semaine 45

## En 5 lignes
zoxide est un outil en ligne de commande, écrit en Rust par Ajeet D'Souza, qui remplace avantageusement la commande `cd` pour naviguer dans un système de fichiers. Son principe : il retient automatiquement, en arrière-plan, les répertoires que tu visites le plus souvent et le plus récemment, en leur attribuant un score de « fréquence × récence ». Au lieu de taper un chemin complet, tu invoques simplement `z` suivi de quelques lettres d'un dossier (par exemple `z proj` pour atteindre `~/code/projects/mon-app`), et zoxide saute directement vers le répertoire correspondant le mieux classé. Il propose aussi une commande `zi` qui s'appuie sur `fzf` pour afficher un sélecteur interactif lorsque plusieurs résultats correspondent. C'est le successeur direct d'outils plus anciens comme `z` (z.sh) ou `autojump`, mais réécrit en Rust pour plus de rapidité et portable sur tous les shells courants (bash, zsh, fish, PowerShell...).

## Pourquoi c'est utile
Dès que ton arborescence de projets s'agrandit et que tu tapes plusieurs fois par jour les mêmes `cd ~/code/clients/dossier-A/sous-dossier`, zoxide élimine ce temps perdu : après quelques jours d'utilisation normale, il a déjà appris tes dossiers de prédilection et te permet d'y revenir en tapant seulement 3 ou 4 lettres, sans jamais avoir à retenir ni retaper un chemin complet.

## Ressources
- 🔗 [ajeetdsouza/zoxide](https://github.com/ajeetdsouza/zoxide) — dépôt GitHub officiel, Ajeet D'Souza (EN), ~10 min de lecture
- 📰 [Using Zoxide: Smarter Cd Command For Linux/macOS](https://computingforgeeks.com/using-zoxide-smarter-cd-command-for-linux-macos/) — Computing for Geeks (EN), ~8 min de lecture
- 🔗 [Differences between zoxide and z/z.lua?](https://github.com/ajeetdsouza/zoxide/discussions/149) — discussion GitHub officielle, réponse du mainteneur (EN), ~5 min de lecture

## Exemple ou mini-exercice
Installe zoxide (`cargo install zoxide`, ou via ton gestionnaire de paquets), puis ajoute à ton fichier de configuration shell (`.bashrc` ou `.zshrc`) :
```bash
eval "$(zoxide init bash)"   # ou zsh, fish, etc.
alias cd="z"
```
Visite ensuite deux ou trois dossiers de ton choix avec `cd` normalement (`cd ~/code/mon-projet`, `cd ~/documents/notes`), puis essaie de revenir dans l'un d'eux depuis n'importe où en tapant simplement `z projet` ou `z notes`. Observe que plus tu répètes ce trajet, plus zoxide le classe haut dans ses résultats.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
