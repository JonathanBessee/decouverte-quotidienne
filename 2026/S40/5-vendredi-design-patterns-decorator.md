# Le pattern Decorator

> Vendredi 2 octobre 2026 · Design Patterns · Semaine 40

## En 5 lignes
Le Decorator est un patron de conception comportemental qui permet d'ajouter dynamiquement de nouvelles responsabilités à un objet, sans toucher à sa classe ni créer une explosion de sous-classes pour chaque combinaison possible. L'idée : on « enveloppe » l'objet d'origine dans un ou plusieurs objets décorateurs qui implémentent la même interface que lui, délèguent l'appel à l'objet enveloppé, puis ajoutent leur propre comportement avant ou après. L'exemple canonique est celui des flux I/O en Java (`new BufferedReader(new FileReader(fichier))`) : chaque couche ajoute une fonctionnalité (bufferisation, lecture de caractères...) sans que les classes de base sachent qu'elles sont décorées. Attention à ne pas confondre ce pattern avec les décorateurs `@` de Python ou les annotations — ces derniers s'appliquent à la définition d'une fonction/classe (à la compilation), alors que le pattern GoF compose des objets à l'exécution.

## Pourquoi c'est utile
Dès que tu te retrouves à vouloir combiner plusieurs options sur un même objet (un café avec ou sans lait, avec ou sans sucre ; une notification par email et/ou SMS et/ou log) sans multiplier les sous-classes pour chaque combinaison, le Decorator te permet d'empiler ces options comme des poupées russes, à l'exécution.

## Ressources
- 🎬 [Decorator Pattern — Design Patterns (ep. 3)](https://www.youtube.com/watch?v=GCraGHx6gso) — Christopher Okhravi (EN), ~12 min
- 📰 [Decorator](https://refactoring.guru/fr/design-patterns/decorator) — Refactoring Guru (FR), ~10 min de lecture
- 🔗 [The Decorator Pattern](https://python-patterns.guide/gang-of-four/decorator-pattern/) — Python Patterns Guide, Brandon Rhodes (EN) — clarifie la nuance entre le pattern GoF et les décorateurs `@` de Python, ~10 min

## Exemple ou mini-exercice
Imagine une classe `Cafe` avec une méthode `cout()` qui retourne `2.0`. Plutôt que de créer `CafeAvecLait`, `CafeAvecSucre`, `CafeAvecLaitEtSucre`, etc., crée un décorateur abstrait `CafeDecorateur` qui implémente la même interface que `Cafe`, enveloppe un `Cafe` existant, et délègue `cout()` en y ajoutant son propre supplément :
```
avecLait = DecorateurLait(Cafe())        // cout() = 2.0 + 0.5
avecLaitEtSucre = DecorateurSucre(avecLait)  // cout() = 2.5 + 0.2
```
Ajoute ensuite un `DecorateurChantilly` sans modifier aucune classe existante.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
