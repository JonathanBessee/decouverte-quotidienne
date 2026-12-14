# Les sealed classes et le pattern matching exhaustif en Java

> Lundi 14 décembre 2026 · Langage & écosystème · Semaine 51

## En 5 lignes
Introduites officiellement en Java 17 (JEP 409), les sealed classes (classes scellées) permettent à une classe ou une interface de restreindre explicitement, via le mot-clé `permits`, la liste complète des sous-classes autorisées à en hériter. Contrairement à une classe ouverte, où n'importe qui peut créer une nouvelle sous-classe sans que le code existant n'en soit informé, une hiérarchie scellée est fermée et entièrement connue du compilateur à la compilation. Combinée aux records (déjà traités dans une fiche précédente de ce carnet) et au pattern matching sur les types dans un `switch` (stabilisé en Java 21 avec JEP 441), cette fermeture permet au compilateur de vérifier l'exhaustivité d'un `switch` : si toutes les sous-classes possibles d'une hiérarchie scellée sont bien traitées dans les différents cas du `switch`, aucune clause `default` n'est nécessaire, et le compilateur garantit qu'aucun cas n'a été oublié.

## Pourquoi c'est utile
Sans sealed classes, ajouter une nouvelle sous-classe à une hiérarchie existante ne provoque aucune erreur de compilation dans le code qui manipule cette hiérarchie via un `switch` ou une suite de `if/else instanceof` : l'oubli ne se révèle souvent qu'au moment de l'exécution, voire jamais si le cas manquant est rare ; avec une hiérarchie scellée et un `switch` exhaustif, le compilateur signale immédiatement toute branche manquante dès qu'un nouveau type est ajouté, ce qui rend le refactoring d'une hiérarchie de types nettement plus sûr.

## Ressources
- 🎬 [Clean Code with Records, Sealed Classes and Pattern Matching](https://www.classcentral.com/classroom/youtube-clean-code-with-records-sealed-classes-and-pattern-matching-by-jose-paumard-195393) — José Paumard, Devoxx (EN), ~50 min
- 📰 [Sealed Classes and Interfaces](https://docs.oracle.com/en/java/javase/17/language/sealed-classes-and-interfaces.html) — Oracle, documentation officielle Java SE 17 (EN), ~12 min de lecture
- 🔗 [pattern-matching-for-switch](https://github.com/SvenWoltmann/pattern-matching-for-switch) — Sven Woltmann (EN), exemples de code, ~18 min de lecture

## Exemple ou mini-exercice
Une hiérarchie scellée de formes géométriques, avec un `switch` exhaustif vérifié à la compilation :
```java
public sealed interface Forme permits Cercle, Rectangle, Triangle {}

public record Cercle(double rayon) implements Forme {}
public record Rectangle(double largeur, double hauteur) implements Forme {}
public record Triangle(double base, double hauteur) implements Forme {}

public double aire(Forme forme) {
    return switch (forme) {
        case Cercle c -> Math.PI * c.rayon() * c.rayon();
        case Rectangle r -> r.largeur() * r.hauteur();
        case Triangle t -> (t.base() * t.hauteur()) / 2;
        // pas de "default" nécessaire : le compilateur sait que
        // Cercle, Rectangle et Triangle sont les SEULES sous-classes possibles
    };
}
```
Essaie d'ajouter une nouvelle forme, par exemple `record Carre(double cote) implements Forme {}`, sans oublier de l'ajouter à la clause `permits` : observe que le `switch` de la méthode `aire` refuse alors de compiler tant que le nouveau cas `Carre` n'a pas été traité explicitement.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
