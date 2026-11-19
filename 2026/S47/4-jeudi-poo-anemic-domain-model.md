# L'anti-pattern du modèle de domaine anémique

> Jeudi 19 novembre 2026 · Conception orientée objet · Semaine 47

## En 5 lignes
Le « modèle de domaine anémique » (Anemic Domain Model), décrit notamment par Martin Fowler, est un anti-pattern où les classes du domaine métier ne contiennent que des données — de simples getters et setters, sans aucune logique métier — tandis que toute la logique réelle se trouve dans des classes « Service » séparées qui manipulent ces objets depuis l'extérieur. Par exemple, une classe `Commande` qui ne fait qu'exposer `getMontant()`, `setStatut()`, et une classe `ServiceCommande` séparée qui contient toute la logique de validation, de calcul et de changement d'état. Ce pattern viole le principe d'encapsulation le plus élémentaire de la programmation orientée objet : un objet devrait regrouper ses données ET les comportements qui leur sont liés, pas seulement exposer ses données pour que d'autres classes les manipulent à sa place — ce qui revient, en pratique, à écrire du code procédural déguisé en classes.

## Pourquoi c'est utile
Dès que tu remarques qu'une classe de ton domaine métier ne contient que des getters/setters et qu'une classe « Service » séparée fait tout le travail réel en lisant et modifiant ses champs depuis l'extérieur, c'est le signe d'un modèle anémique : en déplaçant cette logique directement dans la classe concernée (un « Rich Domain Model »), tu obtiens des invariants métier impossibles à violer par accident, puisque l'objet lui-même garantit sa propre cohérence plutôt que de faire confiance à chaque appelant externe pour bien l'utiliser.

## Ressources
- 🎬 [Curing Your Domain Model Anemia with Effective & Clean Tips from the Real World](https://www.classcentral.com/classroom/youtube-curing-you-domain-model-anemia-with-effective-clean-tips-from-the-real-world-by-edson-yanaga-196990) — Edson Yanaga, conférence Devoxx (EN), ~45 min
- 📰 [AnemicDomainModel](https://www.martinfowler.com/bliki/AnemicDomainModel.html) — Martin Fowler (EN), ~5 min de lecture
- 🔗 [vkhorikov/AnemicDomainModel](https://github.com/vkhorikov/AnemicDomainModel) — Vladimir Khorikov, code avant/après refactoring (EN), ~30 min d'exploration

## Exemple ou mini-exercice
Avant (modèle anémique — la classe `Commande` n'a aucune logique) :
```java
class Commande {
    private double montant;
    private String statut;
    public double getMontant() { return montant; }
    public void setStatut(String s) { this.statut = s; }
}

class ServiceCommande {
    public void annuler(Commande c) {
        if (c.getMontant() > 0 && !c.getStatut().equals("Expediee")) {
            c.setStatut("Annulee");  // rien n'empêche un appel incohérent ailleurs
        }
    }
}
```
Après (modèle riche — la règle vit dans la classe elle-même) :
```java
class Commande {
    private double montant;
    private String statut;

    public void annuler() {
        if (statut.equals("Expediee")) {
            throw new IllegalStateException("Impossible d'annuler une commande déjà expédiée");
        }
        this.statut = "Annulee";
    }
}
```
Cherche maintenant, dans un projet que tu connais, une classe « Service » qui manipule les champs d'un objet de données plutôt que d'appeler une méthode sur cet objet — et déplace cette logique directement dans la classe concernée.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
