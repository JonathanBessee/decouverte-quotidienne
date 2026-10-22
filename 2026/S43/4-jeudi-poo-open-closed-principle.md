# Le principe Ouvert/Fermé (Open/Closed Principle)

> Jeudi 22 octobre 2026 · Conception orientée objet · Semaine 43

## En 5 lignes
Deuxième principe SOLID, l'Open/Closed Principle énonce qu'une classe devrait être « ouverte à l'extension, mais fermée à la modification » : on doit pouvoir ajouter de nouveaux comportements sans modifier le code existant, déjà testé et potentiellement en production. Concrètement, plutôt qu'un `if/else` ou un `switch` qui grossit chaque fois qu'un nouveau cas apparaît (et qu'il faut donc rouvrir et retester à chaque ajout), on conçoit le code autour d'une abstraction (interface ou classe abstraite) que chaque nouveau cas implémente séparément, sans toucher au code appelant existant. C'est le principe théorique qui justifie directement des patterns comme Strategy ou Factory Method : ajouter un nouvel algorithme ou un nouveau type concret se fait en créant une nouvelle classe, jamais en modifiant celles qui existent déjà.

## Pourquoi c'est utile
Dès que l'ajout d'un nouveau cas (un nouveau type de paiement, un nouveau format d'export, une nouvelle règle de calcul) t'oblige à rouvrir et modifier une fonction existante qui fonctionnait déjà pour tous les autres cas, c'est le signe que le code viole l'OCP — et chaque modification de ce type augmente le risque de casser un comportement qui marchait avant, sans lien avec ce que tu voulais ajouter.

## Ressources
- 📰 [Open/Closed Principle in Java](https://www.baeldung.com/java-open-closed-principle) — Baeldung (EN), ~8 min de lecture
- 📰 [The Open-Closed Principle](https://blog.cleancoder.com/uncle-bob/2014/05/12/TheOpenClosedPrinciple.html) — Robert C. Martin, Clean Coder Blog (EN), ~6 min de lecture
- 🔗 [Open-Closed Principle](https://deviq.com/principles/open-closed-principle) — DeviQ (EN), ~5 min de lecture — exemple avant/après et lien explicite avec le pattern Strategy

## Exemple ou mini-exercice
Remplace ce code qu'il faut modifier à chaque nouveau type de remise :
```java
double calculerRemise(String typeClient, double montant) {
    if (typeClient.equals("STANDARD")) return montant * 0.95;
    if (typeClient.equals("PREMIUM")) return montant * 0.90;
    // ajouter un nouveau type = rouvrir cette méthode...
    return montant;
}
```
par une abstraction que chaque type de client implémente séparément :
```java
interface PolitiqueRemise {
    double appliquer(double montant);
}

class RemiseStandard implements PolitiqueRemise {
    public double appliquer(double montant) { return montant * 0.95; }
}

class RemisePremium implements PolitiqueRemise {
    public double appliquer(double montant) { return montant * 0.90; }
}
```
Ajoute ensuite une `RemiseVIP` sans modifier aucune des classes existantes ni le code qui appelle `appliquer()`.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
