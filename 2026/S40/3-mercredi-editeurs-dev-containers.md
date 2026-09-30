# Les Dev Containers

> Mercredi 30 septembre 2026 · Éditeurs & environnements de dev · Semaine 40

## En 5 lignes
Le fameux « ça marche sur ma machine » vient presque toujours du même problème : chaque développeur a sa propre version d'un langage, de librairies système, ou d'outils installés à la main, difficile à reproduire à l'identique chez un collègue ou sur un serveur CI. Les Dev Containers (portés notamment par l'extension VS Code du même nom) résolvent ça en décrivant l'environnement de développement complet — langage, version, extensions, dépendances système — dans un fichier `devcontainer.json` versionné avec le code, qui pilote un conteneur Docker. Quand tu ouvres le projet dans VS Code, l'éditeur construit (ou télécharge) automatiquement ce conteneur et s'y connecte : tu codes normalement dans ton éditeur habituel, mais le terminal, les extensions de langage et l'exécution du code tournent tous à l'intérieur du conteneur, isolés de ta machine. N'importe qui clone le projet, ouvre le dossier, et obtient exactement le même environnement qu'un collègue — même OS, même version de compilateur, mêmes outils — en quelques minutes plutôt qu'en configurant tout à la main.

## Pourquoi c'est utile
Ça élimine à la racine les problèmes d'environnement (« il me manque telle dépendance », « ma version diffère de la tienne ») et permet à un nouvel arrivant sur un projet de devenir productif en quelques minutes, sans jamais avoir à installer manuellement un langage ou un outil sur sa machine personnelle.

## Ressources
- 🎬 [Série pour débutants : Conteneurs de développement](https://learn.microsoft.com/fr-fr/shows/beginners-series-to-dev-containers/) — Microsoft Learn (FR), série de vidéos, ~10 min par épisode
- 📰 [Dev Containers : environnements de développement reproductibles](https://blog.stephane-robert.info/docs/developper/autres-outils/ide/visual-studio-code/devcontainers/) — Blog Stéphane Robert (FR), ~12 min de lecture
- 🔗 [VSCode et Devcontainer, le duo gagnant](https://www.sfeir.dev/product/vscode-et-devcontainer-pour-travailler/) — SFEIR (FR), ~10 min

## Exemple ou mini-exercice
Dans un projet existant, crée un fichier `.devcontainer/devcontainer.json` minimal :
```json
{
  "name": "Mon projet",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {
    "ghcr.io/devcontainers/features/node:1": {}
  }
}
```
Ouvre le dossier dans VS Code, utilise la commande « Reopen in Container », et vérifie dans le terminal intégré que tu es bien à l'intérieur du conteneur (`cat /etc/os-release`) plutôt que sur ta machine hôte.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
