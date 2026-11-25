# Neovim et lazy.nvim

> Mercredi 25 novembre 2026 · Éditeurs & environnements de dev · Semaine 48

## En 5 lignes
Neovim est un fork moderne de l'éditeur Vim, conçu pour être extensible via un langage de script plus accessible (Lua) plutôt que le Vimscript historique de Vim, tout en restant piloté entièrement au clavier et extrêmement léger. lazy.nvim est aujourd'hui le gestionnaire de plugins Neovim le plus populaire : il permet de déclarer chaque plugin souhaité dans un fichier de configuration Lua, avec une syntaxe claire indiquant sa source (généralement un dépôt GitHub) et sa configuration. Son atout principal est le chargement différé (« lazy loading ») : plutôt que de charger tous les plugins au démarrage de l'éditeur, lazy.nvim ne charge chacun d'eux qu'au moment précis où il devient réellement nécessaire — par exemple, un plugin dédié à un langage ne se charge que lorsqu'un fichier de ce langage est ouvert — ce qui réduit considérablement le temps de démarrage de l'éditeur même avec des dizaines de plugins installés.

## Pourquoi c'est utile
Dès que ta configuration Neovim accumule des dizaines de plugins et que le temps de démarrage de l'éditeur commence à se faire sentir, lazy.nvim te permet de garder tous ces plugins installés sans aucun coût au démarrage : chacun ne se charge qu'au moment précis où tu en as réellement besoin, ce qui te permet d'avoir un environnement aussi riche qu'un IDE complet tout en conservant la réactivité instantanée d'un éditeur minimaliste.

## Ressources
- 🎬 [How To Use lazy.nvim For A Simple And Amazing Neovim Config](https://www.youtube.com/watch?v=6nyAlzo-t9G) — Josean Martinez (EN), ~15 min
- 🔗 [folke/lazy.nvim](https://github.com/folke/lazy.nvim) — dépôt GitHub officiel, documentation sur [lazy.folke.io](https://lazy.folke.io/) (EN), ~20 min de lecture
- 🔗 [nvim-lua/kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim) — configuration Neovim de référence minimale utilisant lazy.nvim (EN), ~25 min d'exploration

## Exemple ou mini-exercice
Installe lazy.nvim selon la documentation officielle, puis déclare un premier plugin avec chargement différé basé sur le type de fichier ouvert :
```lua
require("lazy").setup({
  {
    "nvim-treesitter/nvim-treesitter",
    event = "VeryLazy",  -- chargé peu après le démarrage, pas immédiatement
    build = ":TSUpdate",
  },
  {
    "python-mode/python-mode",
    ft = "python",  -- ne se charge que si tu ouvres un fichier .py
  },
})
```
Ouvre Neovim et observe, via la commande `:Lazy`, l'interface qui liste tous tes plugins installés avec leur statut (chargé, en attente, désactivé). Ouvre ensuite un fichier `.py` et relance `:Lazy` : vérifie que le plugin `python-mode`, resté en attente au démarrage, est maintenant passé à l'état « chargé » uniquement parce que tu as ouvert ce type de fichier.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
