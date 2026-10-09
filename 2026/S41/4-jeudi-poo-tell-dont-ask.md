# Le principe « Tell, Don't Ask »

> Jeudi 8 octobre 2026 · Conception orientée objet · Semaine 41

## En 5 lignes
« Tell, Don't Ask » (« dis, ne demande pas ») est un principe de conception orientée objet qui recommande de dire à un objet quoi faire plutôt que de lui demander son état interne pour ensuite prendre des décisions à sa place, depuis l'extérieur. Concrètement, au lieu d'écrire `if (compte.getSolde() < montant) { ... } else { compte.setSolde(compte.getSolde() - montant); }` — qui expose l'état interne du compte et déplace la logique métier hors de la classe — on écrit `compte.retirer(montant)`, et c'est au `Compte` lui-même de vérifier s'il a assez d'argent et de refuser l'opération si besoin. Ce principe est étroitement lié à l'encapsulation et à la loi de Déméter : il déplace la responsabilité de la décision vers l'objet qui détient les données nécessaires pour la prendre correctement, plutôt que de disperser cette logique dans tout le code appelant.

## Pourquoi c'est utile
Dès que tu te retrouves à écrire des `if` qui inspectent l'état interne d'un objet via ses getters pour décider quoi faire ensuite, c'est un signal que cette logique devrait probablement vivre à l'intérieur de l'objet lui-même — ce qui évite de dupliquer la même vérification à chaque endroit du code qui manipule cet objet.

## Ressources
- 📰 [Tell Dont Ask](https://martinfowler.com/bliki/TellDontAsk.html) — Martin Fowler (EN), ~4 min de lecture
- 🔗 [Tell don't ask](https://codurance.com/2014/07/27/tell-dont-ask/) — Codurance (EN), ~6 min de lecture, aborde aussi les limites du principe (notamment avec le TDD)
- 📰 [Tell, Don't Ask Principle Explained in 100 Seconds](https://dev.to/dzungnt98/tell-dont-ask-principle-explained-in-100-seconds-540h) — DEV Community (EN), ~5 min de lecture

## Exemple ou mini-exercice
Remplace ce code qui « demande » l'état du compte depuis l'extérieur :
```java
if (compte.getSolde() >= montant) {
    compte.setSolde(compte.getSolde() - montant);
} else {
    throw new RuntimeException("Solde insuffisant");
}
```
par une méthode qui délègue la décision au `Compte` lui-même :
```java
public class Compte {
    private int solde;

    public void retirer(int montant) {
        if (solde < montant) {
            throw new SoldeInsuffisantException();
        }
        solde -= montant;
    }
}
```
Cherche dans ton propre code un endroit où tu appelles un getter puis fais un `if` sur sa valeur, et déplace cette logique dans une méthode de la classe concernée.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [x] 💛 Favori
