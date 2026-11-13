# Le pattern Template Method

> Vendredi 13 novembre 2026 · Design Patterns · Semaine 46

## En 5 lignes
Le Template Method est un patron de conception comportemental qui définit le squelette d'un algorithme dans une méthode d'une classe abstraite, tout en déléguant certaines étapes précises à des sous-classes via des méthodes abstraites ou protégées que celles-ci doivent implémenter. La méthode « template » elle-même fixe l'ordre des étapes une fois pour toutes et ne peut pas être modifiée par les sous-classes : seules certaines étapes individuelles peuvent varier. C'est souvent comparé — et confondu — avec le pattern Strategy, qui résout un problème similaire (faire varier un comportement) mais par composition plutôt que par héritage : Strategy injecte un comportement entier depuis l'extérieur via une interface, alors que Template Method fixe la structure globale dans la classe de base et ne laisse varier que des étapes isolées à l'intérieur de cette structure imposée.

## Pourquoi c'est utile
Dès que plusieurs classes partagent un même algorithme global avec seulement quelques étapes qui diffèrent d'une variante à l'autre (par exemple plusieurs formats d'export de données qui suivent tous les étapes « ouvrir, lire les données, transformer, écrire, fermer », mais où seule la transformation change), le Template Method te permet d'écrire cette structure commune une seule fois dans la classe de base, en garantissant que toutes les sous-classes respectent le même ordre d'étapes, sans jamais pouvoir l'oublier ou l'inverser par erreur.

## Ressources
- 🎬 [The Template Method Pattern Explained & Implemented in Java | Behavioral Design Patterns](https://www.youtube.com/watch?v=dVrNLhEjL4T) — Geekific (EN), ~6 min
- 📰 [Template Method](https://refactoring.guru/design-patterns/template-method) — Refactoring Guru (EN), ~10 min de lecture
- 🔗 [Pattern to pattern: Template Method and Strategy](https://ieftimov.com/posts/pattern-to-pattern-template-method-and-strategy/) — Ilija Eftimov (EN), ~10 min de lecture

## Exemple ou mini-exercice
Implémente un export de données avec le pattern Template Method :
```java
abstract class ExportateurDonnees {
    // La méthode template : l'ordre des étapes est fixe, non modifiable par les sous-classes
    public final void exporter() {
        ouvrir();
        List<String> donnees = lireDonnees();
        String resultat = transformer(donnees);
        ecrire(resultat);
        fermer();
    }

    protected void ouvrir() { System.out.println("Ouverture de la source..."); }
    protected void fermer() { System.out.println("Fermeture."); }
    protected abstract List<String> lireDonnees();
    protected abstract String transformer(List<String> donnees); // étape variable
    protected abstract void ecrire(String resultat);
}

class ExportateurCSV extends ExportateurDonnees {
    protected List<String> lireDonnees() { return List.of("Alice", "Bob"); }
    protected String transformer(List<String> donnees) { return String.join(",", donnees); }
    protected void ecrire(String resultat) { System.out.println("CSV : " + resultat); }
}
```
Ajoute maintenant une classe `ExportateurJSON` qui réutilise la même méthode `exporter()` héritée, sans jamais la réécrire, en ne personnalisant que `transformer()` et `ecrire()`. Compare ensuite cette approche à ce qu'il faudrait écrire avec le pattern Strategy pour obtenir le même résultat, et identifie dans quel cas chacune des deux approches te semble la plus naturelle.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
