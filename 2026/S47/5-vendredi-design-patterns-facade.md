# Le pattern Facade

> Vendredi 20 novembre 2026 · Design Patterns · Semaine 47

## En 5 lignes
Le Facade est un patron de conception structurel qui fournit une interface simplifiée et unifiée à un sous-système complexe composé de nombreuses classes en interaction. Plutôt que de forcer le code appelant à connaître et à orchestrer lui-même les détails internes d'un sous-système complexe — par exemple, un système de commande impliquant la vérification de l'inventaire, le traitement du paiement, la préparation de l'expédition et l'envoi de notifications —, une classe Facade regroupe ces interactions complexes derrière une méthode simple comme `passerCommande()`. Elle masque la complexité interne du sous-système sans pour autant l'empêcher : un code appelant qui a besoin d'un contrôle plus fin peut toujours accéder directement aux classes internes si nécessaire, la Facade n'étant qu'un point d'entrée simplifié parmi d'autres, pas une barrière absolue.

## Pourquoi c'est utile
Dès que ton code appelant doit connaître et coordonner lui-même l'ordre précis dans lequel appeler quatre ou cinq classes différentes d'un sous-système pour accomplir une seule opération métier, le pattern Facade te permet de déplacer cette connaissance une seule fois dans une classe dédiée : le reste de ton code n'a plus qu'à appeler une méthode unique et claire, sans jamais avoir à se soucier de l'ordre d'appel interne ni des détails d'implémentation du sous-système.

## Ressources
- 🎬 [Facade Pattern](https://www.youtube.com/watch?v=fHPa5xzbpaA) — Web Dev Simplified (EN), ~10 min
- 📰 [Facade](https://refactoring.guru/design-patterns/facade) — Refactoring Guru (EN), ~12 min de lecture
- 🔗 [facade-design-pattern](https://github.com/eMahtab/facade-design-pattern) — exemple de code Java (EN), ~10 min de lecture — complété par [Facade Design Pattern](https://sourcemaking.com/design_patterns/facade) — SourceMaking, qui distingue explicitement Facade et Adapter (EN), ~8 min de lecture

## Exemple ou mini-exercice
Illustre le principe avec un système de commande simplifié :
```java
// Sans Facade : le code appelant doit tout orchestrer lui-même
InventaireService inventaire = new InventaireService();
PaiementService paiement = new PaiementService();
ExpeditionService expedition = new ExpeditionService();
NotificationService notification = new NotificationService();

if (inventaire.verifierStock(produitId)) {
    paiement.traiter(commande);
    expedition.preparer(commande);
    notification.envoyerConfirmation(commande);
}

// Avec Facade : une seule méthode simple
class CommandeFacade {
    public void passerCommande(Commande commande) {
        if (inventaire.verifierStock(commande.getProduitId())) {
            paiement.traiter(commande);
            expedition.preparer(commande);
            notification.envoyerConfirmation(commande);
        }
    }
}

new CommandeFacade().passerCommande(commande);
```
Cherche maintenant, dans un projet que tu connais, un endroit où plusieurs classes doivent systématiquement être appelées ensemble dans un ordre précis pour accomplir une seule opération métier — et regroupe cette orchestration dans une classe Facade dédiée, en vérifiant ensuite que le reste du code appelant devient plus court et plus lisible.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
