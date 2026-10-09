# Le pattern Factory Method

> Vendredi 9 octobre 2026 · Design Patterns · Semaine 41

## En 5 lignes
Le Factory Method est un patron de conception créationnel qui délègue la création d'objets à une méthode dédiée plutôt que d'utiliser directement `new MaClasse()` partout dans le code. Concrètement, une classe abstraite ou une interface définit une méthode « fabrique » (ex. `creerTransport()`) que chaque sous-classe implémente différemment pour retourner le type concret adapté (`Camion`, `Bateau`...). Le code appelant travaille uniquement avec le type abstrait retourné (`Transport`), sans jamais connaître la classe concrète exacte instanciée. C'est différent de l'Abstract Factory, qui regroupe plusieurs méthodes de fabrique liées entre elles (pour créer des familles entières d'objets cohérents) : le Factory Method ne concerne qu'un seul type de produit à la fois.

## Pourquoi c'est utile
Dès que ton code doit choisir dynamiquement quelle classe concrète instancier selon un contexte (une configuration, un type de fichier, un environnement), le Factory Method centralise cette logique de décision dans un seul endroit plutôt que de la disperser dans des `new` éparpillés partout — ce qui rend l'ajout d'un nouveau type beaucoup plus simple.

## Ressources
- 🎬 [Factory — La POO en PHP (17/31)](https://grafikart.fr/tutoriels/factory-570) — Grafikart (FR), ~16 min
- 📰 [Factory Method](https://refactoring.guru/fr/design-patterns/factory-method/php/example) — Refactoring Guru (FR), ~10 min de lecture
- 🔗 [Factory Method vs Abstract Factory: What's the difference?](https://dev.to/buildwithhicham/factory-method-vs-abstract-factory-whats-the-difference-glb) — DEV Community (EN), ~6 min de lecture

## Exemple ou mini-exercice
Remplace cette création directe et rigide :
```java
Transport transport;
if (type.equals("route")) {
    transport = new Camion();
} else {
    transport = new Bateau();
}
```
par une fabrique dédiée à chaque sous-classe d'une classe `LivraisonLogistique` abstraite :
```java
abstract class LivraisonLogistique {
    abstract Transport creerTransport();
    void livrer() {
        Transport t = creerTransport();
        t.livrerColis();
    }
}

class LivraisonRoutiere extends LivraisonLogistique {
    Transport creerTransport() { return new Camion(); }
}

class LivraisonMaritime extends LivraisonLogistique {
    Transport creerTransport() { return new Bateau(); }
}
```
Ajoute ensuite une `LivraisonAerienne` avec un `Avion`, sans modifier aucune classe existante.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
