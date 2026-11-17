# fd, un remplaçant moderne de find

> Mardi 17 novembre 2026 · Outils · Semaine 47

## En 5 lignes
fd est un outil en ligne de commande écrit en Rust par David Peter — le même auteur que l'outil `bat` — qui recherche des fichiers et dossiers par leur nom, avec une syntaxe beaucoup plus simple et intuitive que la commande `find` traditionnelle. Là où `find . -iname "*.txt"` demande de se souvenir d'une syntaxe précise, `fd txt` suffit généralement. fd colore ses résultats, parallélise sa recherche sur plusieurs cœurs (donc nettement plus rapide sur de gros arbres de fichiers), et respecte automatiquement les règles `.gitignore` : il ignore par défaut les fichiers et dossiers que Git lui-même ignorerait, comme `node_modules` ou les fichiers de build, sans configuration supplémentaire.

## Pourquoi c'est utile
Dès que tu cherches un fichier par son nom dans un projet volumineux, fd t'évite à la fois la syntaxe verbeuse de `find` et le bruit inutile des résultats provenant de `node_modules`, `.git` ou d'autres dossiers générés — tu obtiens directement les fichiers qui t'intéressent réellement, triés et colorés, en une fraction du temps que prendrait `find` sur la même recherche.

## Ressources
- 🎬 [The Modern UNIX command "fd" replaces the "find" command with a twist](https://www.linode.com/content/the-modern-unix-command-fd-replaces-the-find-command-with-a-twist) — Linode (EN), ~8 min
- 🔗 [sharkdp/fd](https://github.com/sharkdp/fd) — dépôt GitHub officiel, David Peter (EN), ~12 min de lecture
- 📰 [Finding Files With the fd Command](https://www.akamai.com/cloud/guides/finding-files-with-fd-command/) — Akamai Cloud (EN), ~10 min de lecture

## Exemple ou mini-exercice
Installe fd (`cargo install fd-find`, ou via ton gestionnaire de paquets — parfois sous le nom `fdfind` sur Debian/Ubuntu), puis compare directement les deux commandes sur un même projet :
```bash
find . -iname "*.config.js"              # syntaxe verbeuse, inclut node_modules
fd "\.config\.js$"                        # plus court, ignore node_modules automatiquement
```
Essaie ensuite d'utiliser l'option `-x` pour exécuter une commande sur chaque résultat trouvé :
```bash
fd -e log -x rm    # supprime tous les fichiers .log trouvés
```
Observe que fd ignore automatiquement les fichiers listés dans ton `.gitignore` — crée un fichier temporaire dans un dossier listé dans ce `.gitignore` et vérifie qu'il n'apparaît ni avec `fd` par défaut, ni avec l'option `--no-ignore` qui le fait réapparaître.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
