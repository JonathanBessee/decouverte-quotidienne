# GNU Stow pour gérer ses dotfiles

> Mercredi 2 décembre 2026 · Éditeurs & environnements de dev · Semaine 49

## En 5 lignes
GNU Stow est un petit outil en ligne de commande conçu à l'origine pour gérer des logiciels installés manuellement, mais largement adopté par les développeurs pour une tout autre tâche : organiser leurs « dotfiles », ces fichiers de configuration personnels (`.bashrc`, `.vimrc`, `.gitconfig`...) habituellement dispersés directement dans le dossier personnel. L'idée consiste à ranger chaque groupe de fichiers de configuration dans un dossier dédié d'un dépôt git central (par exemple `dotfiles/vim/.vimrc`), puis à laisser Stow créer automatiquement les liens symboliques qui font apparaître ces fichiers à leur emplacement attendu (`~/.vimrc`). Le dépôt entier devient ainsi versionné, partageable entre plusieurs machines, et chaque paquet de configuration peut être activé ou retiré d'un coup avec une seule commande (`stow vim` ou `stow -D vim`).

## Pourquoi c'est utile
Sans un tel outil, reproduire sa configuration personnelle sur une nouvelle machine implique de copier des fichiers à la main un par un, et ne garde aucune trace de leur évolution ; avec Stow, toute la configuration d'une machine est versionnée dans un seul dépôt git, et l'installer sur une nouvelle machine se résume à cloner le dépôt puis lancer `stow */` — un gain de temps réel pour quiconque gère plusieurs ordinateurs ou réinstalle son environnement régulièrement.

## Ressources
- 🎬 [Demo: Manage dotfiles with GNU Stow](https://protesilaos.com/archive-codelog/2019/2019-05-21-gnu-stow-demo) — Protesilaos Stavrou (EN), ~15 min
- 📰 [GNU Stow manual](https://www.gnu.org/software/stow/manual/stow.html) — Projet GNU, documentation officielle (EN), ~20 min de lecture
- 🔗 [How to manage your dotfiles like a pro with Git and Stow](https://dev.to/crafts69guy/how-to-manage-your-dotfiles-like-a-pro-with-git-and-stow-3pg1) — DEV Community (EN), ~8 min de lecture (avec aide-mémoire des commandes)

## Exemple ou mini-exercice
Organise une configuration vim fictive avec Stow :
```bash
mkdir -p ~/dotfiles/vim
echo 'set number' > ~/dotfiles/vim/.vimrc

cd ~/dotfiles
stow vim
# crée automatiquement le lien symbolique ~/.vimrc -> ~/dotfiles/vim/.vimrc
ls -la ~/.vimrc

# pour désactiver ce paquet de configuration :
stow -D vim
# le lien symbolique disparaît, le fichier original reste intact dans ~/dotfiles/vim/
```
Essaie d'ajouter un second paquet (`~/dotfiles/git/.gitconfig`) et observe que `stow git` installe ce nouveau paquet indépendamment, sans toucher au paquet `vim` déjà en place.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
