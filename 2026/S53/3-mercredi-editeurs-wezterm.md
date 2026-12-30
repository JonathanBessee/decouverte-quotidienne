# WezTerm, l'émulateur de terminal moderne

> Mercredi 30 décembre 2026 · Éditeurs & environnements de dev · Semaine 53

## En 5 lignes
WezTerm est un émulateur de terminal moderne écrit en Rust, dont le rendu de texte est accéléré par le GPU, ce qui le rend particulièrement rapide même en cas d'affichage intensif (gros volumes de logs qui défilent, par exemple). Contrairement à tmux ou Zellij, déjà traités dans ce carnet, qui sont des programmes de multiplexage lancés à l'intérieur d'un terminal classique, WezTerm intègre nativement ses propres fonctionnalités de multiplexage (plusieurs volets et onglets dans une même fenêtre) directement au niveau de l'émulateur lui-même, sans dépendre d'un terminal sous-jacent. Sa configuration s'écrit entièrement en Lua, un vrai langage de programmation plutôt qu'un simple fichier de clés-valeurs, ce qui permet des personnalisations dynamiques (changer de thème de couleurs selon l'heure de la journée, par exemple) difficiles à obtenir avec la configuration plus statique d'autres émulateurs de terminal.

## Pourquoi c'est utile
Utiliser un émulateur de terminal qui intègre nativement le multiplexage évite d'empiler deux couches logicielles distinctes (l'émulateur de terminal, puis un multiplexeur lancé à l'intérieur) avec leurs raccourcis clavier et leurs réglages propres à chacune, parfois en conflit l'un avec l'autre ; l'accélération GPU apporte en prime un gain de réactivité perceptible sur les machines récentes, en particulier pour les flux d'affichage très denses.

## Ressources
- 📰 [Multiplexing](https://wezterm.org/multiplexing.html) — documentation officielle WezTerm (EN), ~8 min de lecture
- 📰 [Quelques gemmes en CLI](https://linuxfr.org/users/jeanclaude-2/journaux/quelques-gemmes-en-cli) — jeanclaude-2, LinuxFr.org, ~8 min de lecture (aborde WezTerm parmi d'autres outils CLI)
- 🔗 [From iTerm To WezTerm](https://dev.to/vladkens/from-iterm-to-wezterm-1meo) — vladkens, DEV Community (EN), ~7 min de lecture

## Exemple ou mini-exercice
Un extrait de configuration WezTerm en Lua qui divise la fenêtre en deux volets au démarrage :
```lua
-- ~/.wezterm.lua
local wezterm = require("wezterm")
local config = wezterm.config_builder()

config.color_scheme = "Tokyo Night"
config.font_size = 13.0

wezterm.on("gui-startup", function()
  local tab, pane, window = wezterm.mux.spawn_window({})
  pane:split({ direction = "Right" })
end)

return config
```
Lance WezTerm avec ce fichier de configuration : la fenêtre s'ouvre directement avec deux volets côte à côte. Essaie ensuite de modifier le choix du thème de couleurs (`config.color_scheme`) en fonction de l'heure système, en utilisant une simple condition Lua — un réglage dynamique impossible à exprimer dans un fichier de configuration purement statique.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
