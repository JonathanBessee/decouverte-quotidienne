# jq — traiter du JSON en ligne de commande

> Mardi 20 octobre 2026 · Outils · Semaine 43

## En 5 lignes
jq est un outil en ligne de commande qui filtre, transforme et formate du JSON, un peu comme sed ou awk le font pour du texte brut. Au lieu de lire un gros blob JSON illisible renvoyé par une API, tu le passes dans `jq` avec un filtre qui en extrait exactement ce qui t'intéresse : `curl api.exemple.com/users | jq '.[] | .nom'` extrait le champ `nom` de chaque élément d'un tableau JSON. jq dispose de son propre petit langage de filtres, qui permet de naviguer dans des structures imbriquées, de filtrer avec des conditions (`select()`), de transformer les données (`map()`), et de reconstruire un nouveau JSON à partir de l'ancien.

## Pourquoi c'est utile
Dès que tu travailles avec des API REST ou des fichiers de configuration JSON depuis le terminal, jq évite d'écrire un script Python ou Node juste pour extraire trois champs d'une réponse — un simple filtre jq en une ligne suffit, directement dans un pipe shell.

## Ressources
- 📘 [jq Manual](https://jqlang.org/manual/) — documentation officielle (EN), ~15 min de lecture
- 📰 [Mastering jq: A Quick Guide to Get You Started](https://dev.to/sergiomarcial/mastering-jq-a-quick-guide-to-get-you-started-4mm6) — DEV Community (EN), ~10 min de lecture
- 🔗 [jq cheat sheet](https://dev.to/cheatsheetmaker/jq-cheat-sheet-4ka1) — DEV Community (EN), ~4 min de lecture

## Exemple ou mini-exercice
À partir d'une réponse d'API comme :
```json
[
  { "nom": "Alice", "age": 30 },
  { "nom": "Bob", "age": 17 }
]
```
extrais uniquement les noms des personnes majeures :
```bash
curl -s api.exemple.com/users | jq '.[] | select(.age >= 18) | .nom'
```
Puis reconstruis un nouveau JSON ne gardant que les champs `nom` et `age`, renommés en français :
```bash
curl -s api.exemple.com/users | jq '[.[] | {prenom: .nom, ans: .age}]'
```

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
