# chezmoi, un gestionnaire de dotfiles

> Mercredi 18 novembre 2026 · Éditeurs & environnements de dev · Semaine 47

## En 5 lignes
chezmoi est un outil en ligne de commande écrit en Go par Tom Payne, qui gère tes fichiers de configuration personnels — tes « dotfiles » comme `.bashrc`, `.vimrc`, `.gitconfig` — de façon centralisée et versionnée dans un dépôt Git. Plutôt que de copier manuellement ces fichiers d'une machine à l'autre (ou de les oublier), chezmoi les synchronise en une seule commande sur n'importe quelle nouvelle machine. Son point fort : les templates, qui permettent d'avoir des variantes d'un même fichier de configuration selon la machine (par exemple, une configuration Git avec une adresse e-mail professionnelle sur ton ordinateur de travail et personnelle sur ton ordinateur perso), tout en gardant une seule source versionnée dans Git plutôt que des copies divergentes impossibles à synchroniser proprement.

## Pourquoi c'est utile
Dès que tu dois reconfigurer un nouvel ordinateur, un conteneur de développement ou une machine virtuelle, chezmoi t'évite de reconstruire à la main des heures de configuration personnalisée (alias, raccourcis, thèmes, plugins) : une seule commande (`chezmoi init --apply ton-depot-github`) restaure instantanément l'intégralité de ton environnement tel que tu l'as laissé, avec les variantes propres à chaque machine gérées automatiquement par les templates.

## Ressources
- 🎬 [Vidéos officielles sur chezmoi](https://www.chezmoi.io/links/videos) — chezmoi.io, page curée de conférences et démonstrations (EN), ~20 min pour la conférence FOSDEM 2021 de Tom Payne
- 🔗 [twpayne/chezmoi](https://github.com/twpayne/chezmoi) — dépôt GitHub officiel, Tom Payne (EN), ~12 min de lecture
- 📰 [A Brief Guide to Manage Dotfiles](https://dev.to/jerrynsh/a-brief-guide-to-manage-dotfiles-1h59) — Jerry Ng, DEV Community (EN), ~10 min de lecture

## Exemple ou mini-exercice
Initialise chezmoi sur ta machine actuelle, ajoute un fichier de configuration existant, puis publie-le dans un dépôt Git :
```bash
chezmoi init
chezmoi add ~/.gitconfig
chezmoi cd            # ouvre le dépôt local géré par chezmoi
git remote add origin https://github.com/ton-compte/dotfiles.git
chezmoi git push
```
Sur une seconde machine (ou une VM de test), restaure l'intégralité de cette configuration en une seule commande :
```bash
chezmoi init --apply https://github.com/ton-compte/dotfiles.git
```
Essaie ensuite de transformer ton `.gitconfig` en template chezmoi (`chezmoi add --template ~/.gitconfig`) pour qu'il insère automatiquement une adresse e-mail différente selon que la variable de machine indique un contexte professionnel ou personnel.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
