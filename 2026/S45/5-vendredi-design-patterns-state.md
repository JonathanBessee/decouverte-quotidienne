# Le pattern State

> Vendredi 6 novembre 2026 · Design Patterns · Semaine 45

## En 5 lignes
Le State est un patron de conception comportemental qui permet à un objet de changer de comportement selon son état interne, en déléguant chaque comportement à une classe dédiée plutôt qu'en multipliant les conditions `if`/`switch` sur une variable d'état. Exemple classique : une `Commande` qui se comporte différemment selon qu'elle est « En attente », « Payée », « Expédiée » ou « Annulée » — plutôt que de tester cette variable dans chaque méthode (`annuler()`, `expedier()`, `payer()`), chaque état devient une classe à part implémentant une interface commune, et l'objet `Commande` délègue simplement l'appel à son état courant. Quand l'état change, l'objet remplace sa référence vers l'implémentation de l'état, et son comportement change automatiquement sans toucher au code appelant.

## Pourquoi c'est utile
Dès qu'une classe accumule des conditions répétées sur une même variable d'état dans plusieurs méthodes différentes (le même `switch(statut)` qui réapparaît partout), le pattern State regroupe toute la logique propre à un état donné au même endroit, rend l'ajout d'un nouvel état (sans toucher aux états existants) beaucoup plus sûr, et élimine le risque d'oublier de mettre à jour un des multiples `if` dispersés dans la classe.

## Ressources
- 🎬 [State Pattern – Design Patterns (ep 17)](https://www.youtube.com/playlist?list=PLrhzvIcii6GNjpARdnO4ueTUAVR9eMBpc) — Christopher Okhravi (EN), ~20 min
- 📰 [State](https://refactoring.guru/design-patterns/state) — Refactoring Guru (EN), ~10 min de lecture
- 🔗 [Design Pattern: State vs. Strategy](https://www.baeldung.com/cs/design-state-pattern-vs-strategy-pattern) — Baeldung (EN), ~8 min de lecture

## Exemple ou mini-exercice
Implémente les états d'une commande avec le pattern State :
```java
interface EtatCommande {
    void payer(Commande c);
    void expedier(Commande c);
    void annuler(Commande c);
}

class EnAttente implements EtatCommande {
    public void payer(Commande c) { c.changerEtat(new Payee()); }
    public void expedier(Commande c) { System.out.println("Impossible : pas encore payée"); }
    public void annuler(Commande c) { c.changerEtat(new Annulee()); }
}

class Payee implements EtatCommande {
    public void payer(Commande c) { System.out.println("Déjà payée"); }
    public void expedier(Commande c) { c.changerEtat(new Expediee()); }
    public void annuler(Commande c) { c.changerEtat(new Annulee()); }
}

class Commande {
    private EtatCommande etat = new EnAttente();
    public void changerEtat(EtatCommande e) { this.etat = e; }
    public void payer() { etat.payer(this); }
    public void expedier() { etat.expedier(this); }
    public void annuler() { etat.annuler(this); }
}
```
Ajoute maintenant un état `Expediee` et `Annulee` complets, puis essaie d'appeler `annuler()` sur une commande déjà expédiée : décide, dans la classe `Expediee`, si cette transition doit être autorisée ou refusée — sans jamais avoir à modifier la classe `Commande` elle-même.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
