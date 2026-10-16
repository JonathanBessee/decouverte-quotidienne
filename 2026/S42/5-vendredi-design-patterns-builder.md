# Le pattern Builder

> Vendredi 16 octobre 2026 · Design Patterns · Semaine 42

## En 5 lignes
Le Builder est un patron de conception créationnel qui sépare la construction d'un objet complexe (avec de nombreux paramètres optionnels) de sa représentation finale, en déléguant cette construction à un objet dédié. Plutôt qu'un constructeur avec dix paramètres dont la moitié sont optionnels — illisible et source d'erreurs si on inverse deux arguments du même type —, on construit l'objet étape par étape via des méthodes qui retournent le builder lui-même (`.avecNom("Pizza").avecTaille("L").avecFromageSupp()`), ce qui permet un enchaînement fluide (« method chaining »), avant d'appeler une méthode finale `.construire()` qui produit l'objet immuable. Le pattern Builder se distingue du Factory Method : la Factory choisit quelle classe concrète instancier parmi plusieurs, tandis que le Builder construit un seul type d'objet complexe pièce par pièce.

## Pourquoi c'est utile
Dès qu'une classe accumule de nombreux paramètres optionnels dans son constructeur (le fameux « constructeur télescopique »), le Builder rend la construction d'un objet lisible et explicite sur ce que chaque valeur représente, sans avoir à multiplier les constructeurs surchargés pour chaque combinaison possible de paramètres.

## Ressources
- 📰 [Monteur (Builder)](https://refactoring.guru/fr/design-patterns/builder) — Refactoring Guru (FR), ~8 min de lecture
- 📰 [Builder Pattern vs. Factory Pattern](https://www.baeldung.com/cs/builder-pattern-vs-factory-pattern) — Baeldung (EN), ~7 min de lecture
- 🔗 [Builder Pattern](https://www.vogella.com/tutorials/DesignPatternBuilder/article.html) — Vogella (EN), ~10 min de lecture, exemple concret de builder fluide en Java

## Exemple ou mini-exercice
Remplace ce constructeur télescopique et illisible :
```java
Pizza pizza = new Pizza("Margherita", "L", true, false, true, 2);
```
par un builder fluide où chaque étape est explicite :
```java
Pizza pizza = new PizzaBuilder()
    .avecNom("Margherita")
    .avecTaille("L")
    .avecFromageSupplementaire()
    .sansOlives()
    .avecNombrePortions(2)
    .construire();
```
Implémente `PizzaBuilder` avec des champs correspondant à chaque option, des méthodes qui modifient ces champs et retournent `this`, et une méthode `construire()` qui produit l'objet `Pizza` final et immuable.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
