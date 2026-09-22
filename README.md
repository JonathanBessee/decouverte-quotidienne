# Découverte quotidienne

Un sujet par jour, un approfondissement par semaine. Les fiches sont générées chaque matin (8h Paris) par une routine Claude, en deux volets indépendants : culture générale et code / ingénierie logicielle. Les deux volets partagent le même dossier hebdomadaire `AAAA/Sxx/` et le même `historique.md` ; le domaine de chaque fiche indique à quel volet elle appartient.

## Volet culture générale

| Jour | Domaine |
|---|---|
| Lundi | Histoire |
| Mardi | Sciences |
| Mercredi | Société & économie |
| Jeudi | Arts & culture |
| Vendredi | Philosophie & psychologie |
| Samedi | Géographie & nature |
| Dimanche | Approfondissement d'un sujet de la semaine |

## Volet code & ingénierie logicielle

| Jour | Domaine |
|---|---|
| Lundi | Langage & écosystème (rotation hebdomadaire : C → Java/Spring → TypeScript/Vue → Python → Rust) |
| Mardi | Outils (Git, GitHub, GitLab, CI/CD…) |
| Mercredi | Éditeurs & environnements de dev (VS Code, JetBrains, Neovim, terminaux…) |
| Jeudi | Conception orientée objet |
| Vendredi | Design Patterns |
| Samedi | Architecture logicielle |
| Dimanche | Approfondissement d'un sujet code de la semaine |

## Mode d'emploi

1. Lire la ou les fiches du jour (~2 min chacune), puis explorer les ressources (~15-20 min).
2. Remplir la section **Mes 3 points retenus** (technique Feynman : l'expliquer simplement).
3. Cocher `- [x] ⭐ Approfondir ce sujet dimanche` sur la fiche préférée de la semaine (un ⭐ par volet).
   Sans case cochée, le dimanche porte sur le sujet jugé le plus riche.
4. Cocher `- [x] 💛 Favori` sur toute fiche qui mérite d'être gardée sous la main, cette semaine-ci ou plus tard.
   La routine ajoute automatiquement un lien vers ces fiches dans `favoris.md`.

## Organisation

- `AAAA/Sxx/` : toutes les fiches (culture générale + code), un dossier par semaine ISO (ex. `2026/S38/`). Le nom de fichier (`<n>-<jour>-<domaine-slug>-<sujet-slug>.md`) distingue les deux volets par son domaine.
- `historique.md` : tous les sujets déjà traités, culture générale et code confondus (évite les doublons)
- `favoris.md` : index (liens, pas de copie) des fiches cochées `💛 Favori`, classées Culture générale / Code
