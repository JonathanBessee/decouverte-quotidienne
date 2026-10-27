# fzf — fuzzy finder en ligne de commande

> Mardi 27 octobre 2026 · Outils · Semaine 44

## En 5 lignes
fzf est un outil en ligne de commande de recherche floue (« fuzzy finder ») interactif : tu lui donnes une liste (de fichiers, de lignes, de n'importe quel flux texte) et il affiche une interface de filtrage en temps réel où tu tapes quelques lettres approximatives pour réduire instantanément la liste aux résultats pertinents, sans avoir besoin de connaître l'orthographe exacte ou l'ordre des caractères. Son usage le plus courant passe par son intégration shell : une fois installé, `Ctrl+R` remplace la recherche d'historique de commandes classique de bash/zsh par une interface fzf bien plus rapide à filtrer, `Ctrl+T` insère un chemin de fichier trouvé par recherche floue dans la commande en cours, et `Alt+C` permet de `cd` instantanément dans n'importe quel sous-dossier retrouvé par recherche floue.

## Pourquoi c'est utile
Dès que tu passes du temps à chercher un fichier dans une arborescence profonde, une commande précise dans ton historique shell, ou une branche git parmi des dizaines, fzf élimine le besoin de taper un chemin ou une commande complète et exacte — quelques lettres approximatives dans le bon ordre suffisent à retrouver ce que tu cherches en une fraction de seconde.

## Ressources
- 🎬 [fzf — command-line fuzzy finder](https://www.youtube.com/watch?v=qgG5Jhi_Els) — Alexey Samoshkin (EN), ~9 min
- 📘 [junegunn/fzf](https://github.com/junegunn/fzf) — dépôt officiel sur GitHub (EN), ~10 min de lecture
- 🔗 [fzf: Shell Integration](https://junegunn.github.io/fzf/shell-integration/) — documentation officielle (EN), ~5 min de lecture

## Exemple ou mini-exercice
Une fois fzf installé et son intégration shell activée, essaie ces trois raccourcis dans un terminal :
```bash
# Ctrl+R : recherche floue dans l'historique de commandes
# tape quelques lettres d'une commande que tu as lancée récemment

# Ctrl+T : insère un chemin de fichier trouvé par recherche floue
git add $(fzf)

# Alt+C : navigue instantanément dans un sous-dossier
# tape quelques lettres du nom du dossier recherché
```
Combine ensuite fzf avec une autre commande pour créer ton propre raccourci, par exemple basculer rapidement de branche git : `git checkout $(git branch | fzf)`.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
