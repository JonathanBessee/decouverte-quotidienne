# L'immutabilité des objets

> Jeudi 26 novembre 2026 · Conception orientée objet · Semaine 48

## En 5 lignes
Un objet immuable est un objet dont l'état interne ne peut plus jamais changer une fois qu'il a été créé — toute « modification » apparente nécessite en réalité de créer un nouvel objet plutôt que de modifier l'objet existant sur place. En pratique : au lieu d'une méthode `ajouterMontant(100)` qui modifie un objet `Compte` existant, on préfère une méthode qui retourne un nouvel objet `Compte` avec le nouveau solde, laissant l'original totalement intact. Cette approche élimine toute une catégorie de bugs liés aux effets de bord partagés — deux parties du code qui pensent chacune détenir leur propre copie d'un objet, alors qu'elles partagent en réalité la même référence mutable, et dont l'une modifie l'état sans que l'autre ne le sache. Elle simplifie aussi énormément le raisonnement dans un contexte concurrent : un objet immuable ne peut jamais se trouver dans un état incohérent observé par un autre thread pendant sa modification, puisqu'il ne peut tout simplement jamais être modifié.

## Pourquoi c'est utile
Dès que tu passes un même objet à plusieurs endroits de ton code (ou entre plusieurs threads) et que tu dois constamment te demander « est-ce que quelqu'un d'autre a pu modifier cet objet depuis que je l'ai récupéré ? », l'immutabilité élimine complètement cette question : un objet immuable garde pour toujours l'état qu'il avait à sa création, ce qui te permet de le partager librement sans jamais craindre qu'il change sous tes pieds.

## Ressources
- 🎬 [Refactoring to Immutability](https://www.classcentral.com/classroom/youtube-refactoring-to-immutability-kevlin-henney-215536) — Kevlin Henney, conférence NDC (EN), ~60 min
- 📰 [Immutable Objects in Java](https://www.baeldung.com/java-immutable-object) — Baeldung (EN), ~10 min de lecture
- 🔗 [Immutable (& Persistent) Data Structures](https://roberterdin.github.io/2017/09/immutable-persistent-data-structures) — Robert Erdin (EN), ~10 min de lecture — explique le partage structurel permettant d'éviter de copier intégralement un objet à chaque modification

## Exemple ou mini-exercice
Avant (objet mutable — effet de bord partagé possible) :
```java
class Compte {
    private double solde;
    public void ajouterMontant(double montant) { this.solde += montant; }
    public double getSolde() { return solde; }
}

Compte c1 = new Compte();
Compte c2 = c1;        // c2 référence le même objet que c1
c2.ajouterMontant(100); // c1.getSolde() a aussi changé, à l'insu de qui détient c1
```
Après (objet immuable — aucune modification possible après création) :
```java
final class Compte {
    private final double solde;
    public Compte(double solde) { this.solde = solde; }
    public Compte ajouterMontant(double montant) {
        return new Compte(this.solde + montant); // nouvel objet, l'original reste intact
    }
    public double getSolde() { return solde; }
}

Compte c1 = new Compte(0);
Compte c2 = c1.ajouterMontant(100); // c1 reste à 0, c2 est un nouvel objet à 100
```
Cherche maintenant, dans un projet que tu connais, une classe mutable partagée entre plusieurs parties du code — et évalue ce qu'il faudrait changer pour la rendre immuable, en identifiant tous les appelants qui devraient alors utiliser la valeur de retour plutôt que de compter sur une modification sur place.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
