# Le principe de segrégation des interfaces (ISP)

> Jeudi 12 novembre 2026 · Conception orientée objet · Semaine 46

## En 5 lignes
L'Interface Segregation Principle, le « I » de SOLID, stipule qu'aucune classe ne devrait être forcée de dépendre de méthodes qu'elle n'utilise pas. Plutôt que de créer une interface unique et volumineuse regroupant toutes les méthodes possibles d'un domaine, il vaut mieux créer plusieurs interfaces plus petites et spécifiques, que chaque classe implémente seulement selon ses besoins réels. L'exemple classique : une interface `Travailleur` avec des méthodes `travailler()` et `manger()` force une classe `Robot` à implémenter une méthode `manger()` qui n'a strictement aucun sens pour elle — soit en laissant un corps vide absurde, soit en levant une exception à chaque appel. La solution consiste à scinder cette interface trop large en deux interfaces séparées, `Travailleur` et `Mangeur`, que chaque classe implémente uniquement si le comportement correspondant la concerne réellement.

## Pourquoi c'est utile
Dès qu'une interface large te force à implémenter des méthodes vides, qui lancent une exception, ou qui n'ont simplement aucun sens pour certaines des classes qui doivent pourtant la respecter, c'est le signe qu'elle regroupe en réalité plusieurs responsabilités distinctes qui devraient être séparées — en la scindant en interfaces plus petites et cohérentes, chaque classe ne dépend plus que de ce dont elle a réellement besoin, ce qui limite l'impact d'un changement futur aux seules classes concernées.

## Ressources
- 🎬 [Interface Segregation Principle (SOLID) | Code Walks 023](https://www.espinoinsurance.com/video/ylgxNnv8fqG/Interface-Segregation-Principle-SOLID-Code-Walks-023.html) — Code Walks (EN), ~10 min
- 📰 [Introduction to the Interface Segregation Principle](https://www.baeldung.com/cs/systems-design-interface-segregation-principle) — Baeldung (EN), ~8 min de lecture
- 🔗 [Interface Segregation Principle (ISP)](https://blog.logrocket.com/interface-segregation-principle-isp/) — LogRocket Blog (EN), ~10 min de lecture

## Exemple ou mini-exercice
Avant (violation de l'ISP — interface trop large) :
```java
interface Travailleur {
    void travailler();
    void manger();
}

class Humain implements Travailleur {
    public void travailler() { /* ... */ }
    public void manger() { /* ... */ }
}

class Robot implements Travailleur {
    public void travailler() { /* ... */ }
    public void manger() { throw new UnsupportedOperationException(); } // n'a aucun sens
}
```
Après (respect de l'ISP — interfaces séparées) :
```java
interface Travailleur {
    void travailler();
}

interface Mangeur {
    void manger();
}

class Humain implements Travailleur, Mangeur {
    public void travailler() { /* ... */ }
    public void manger() { /* ... */ }
}

class Robot implements Travailleur {
    public void travailler() { /* ... */ }
    // n'implémente plus Mangeur, puisque ça n'a jamais eu de sens pour lui
}
```
Cherche maintenant, dans un projet que tu connais, une interface qui force au moins une classe à implémenter une méthode vide, inutilisée, ou qui lève systématiquement une exception — c'est généralement le signe qu'elle devrait être scindée selon ce même principe.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
