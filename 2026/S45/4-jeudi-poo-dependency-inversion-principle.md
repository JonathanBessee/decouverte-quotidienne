# Le principe d'inversion des dépendances (DIP)

> Jeudi 5 novembre 2026 · Conception orientée objet · Semaine 45

## En 5 lignes
Le Dependency Inversion Principle, le « D » de SOLID, énonce deux règles complémentaires : les modules de haut niveau (la logique métier) ne doivent pas dépendre directement des modules de bas niveau (les détails techniques comme une base de données ou une API externe), et les deux doivent dépendre d'abstractions communes (des interfaces) ; de plus, ces abstractions ne doivent jamais dépendre des détails — ce sont les détails qui doivent se conformer aux abstractions. Concrètement, au lieu qu'une classe `ServiceCommande` instancie directement une classe concrète `BaseDeDonneesMySQL`, elle dépend d'une interface `Repository` dont `BaseDeDonneesMySQL` n'est qu'une implémentation parmi d'autres possibles. Le sens habituel de la dépendance (le code métier dépend du détail technique) se trouve ainsi « inversé » : c'est désormais le détail technique qui dépend de l'abstraction définie par le métier. Ce principe est souvent confondu avec l'injection de dépendances (Dependency Injection), qui n'est que le mécanisme technique permettant de fournir concrètement ces implémentations — DIP est le principe de conception, DI est l'outil qui permet de l'appliquer.

## Pourquoi c'est utile
Dès que ta logique métier se retrouve couplée en dur à un détail technique précis (un moteur de base de données, une bibliothèque HTTP, un fournisseur de paiement), DIP te permet de rendre ce détail interchangeable sans toucher au code métier : tu peux remplacer `BaseDeDonneesMySQL` par `BaseDeDonneesEnMemoire` pour tes tests, ou par `BaseDeDonneesPostgreSQL` en production, simplement parce que ton code métier ne connaît que l'interface `Repository` et jamais l'implémentation concrète.

## Ressources
- 🎬 [SOLID – Dependency Inversion Principle](https://codely.com/en/blog/solid-dependency-inversion-principle) — Codely (EN), tutoriel vidéo avec cas pratique de refactoring, ~10 min
- 📰 [Dependency Inversion Principle](https://www.baeldung.com/cs/dip) — Baeldung (EN), ~10 min de lecture
- 🔗 [Differentiating the Dependency Inversion Principle and Dependency Injection](https://embeddedartistry.com/fieldatlas/differentiating-the-dependency-inversion-principle-and-dependency-injection/) — Embedded Artistry (EN), ~7 min de lecture

## Exemple ou mini-exercice
Avant (violation de DIP — couplage direct à l'implémentation) :
```java
class ServiceCommande {
    private BaseDeDonneesMySQL bdd = new BaseDeDonneesMySQL();

    public void enregistrer(Commande c) {
        bdd.inserer(c);
    }
}
```
Après (respect de DIP — dépendance à une abstraction) :
```java
interface Repository {
    void inserer(Commande c);
}

class BaseDeDonneesMySQL implements Repository {
    public void inserer(Commande c) { /* ... */ }
}

class ServiceCommande {
    private final Repository repository;

    public ServiceCommande(Repository repository) {
        this.repository = repository;
    }

    public void enregistrer(Commande c) {
        repository.inserer(c);
    }
}
```
Essaie maintenant d'écrire une classe `RepositoryEnMemoire implements Repository` qui stocke simplement les commandes dans une liste, et utilise-la pour tester `ServiceCommande` sans jamais toucher à une vraie base de données.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
