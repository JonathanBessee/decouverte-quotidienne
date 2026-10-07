# direnv : des variables d'environnement par projet, chargées automatiquement

> Mercredi 7 octobre 2026 · Éditeurs & environnements de dev · Semaine 41

## En 5 lignes
direnv est un petit utilitaire shell qui charge et décharge automatiquement des variables d'environnement selon le répertoire dans lequel tu te trouves. Tu places un fichier `.envrc` à la racine d'un projet, tu y définis des variables (`export API_URL=http://localhost:3000`), puis tu l'autorises une fois avec `direnv allow`. À partir de là, chaque fois que tu entres dans ce dossier (avec `cd`), direnv injecte automatiquement ces variables dans ton shell — et les retire proprement dès que tu en sors. Plus besoin de `source .env` manuellement, ni de mélanger les variables de deux projets différents dans le même terminal.

## Pourquoi c'est utile
Si tu jongles entre plusieurs projets qui ont chacun leurs propres identifiants de base de données, URLs d'API ou versions d'outils, direnv élimine le risque classique d'exécuter une commande dans le mauvais contexte avec les mauvaises variables — chaque dossier a son propre environnement, isolé et chargé sans y penser.

## Ressources
- 🎬 [direnv setup demo](https://youtu.be/WejwaLluY70) — Chris McCormick (EN), ~8 min
- 📰 [direnv](https://direnv.net) — documentation officielle, direnv.net (EN), ~10 min de lecture
- 🔗 [One Environment Per Project: Manage Directory-Scoped Envs With direnv in POSIX Systems](https://dev.to/otamm/one-environment-per-project-manage-directory-scoped-envs-with-direnv-in-posix-systems-4n3c) — dev.to (EN), ~8 min de lecture

## Exemple ou mini-exercice
Dans un dossier de projet, crée un fichier `.envrc` :
```bash
export DATABASE_URL="postgres://localhost/mon_projet_dev"
export DEBUG=true
```
Puis autorise-le :
```bash
direnv allow
```
Entre et sors du dossier (`cd ..` puis `cd mon-projet`) et vérifie avec `echo $DATABASE_URL` que la variable apparaît uniquement quand tu es dans ce dossier, et disparaît dès que tu en sors.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
