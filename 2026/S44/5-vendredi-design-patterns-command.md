# Le pattern Command

> Vendredi 30 octobre 2026 · Design Patterns · Semaine 44

## En 5 lignes
Le Command est un patron de conception comportemental qui encapsule une requête ou une action sous forme d'objet autonome, plutôt que de l'exécuter directement par un simple appel de méthode. Chaque commande implémente généralement une interface commune avec une méthode `executer()` (et souvent `annuler()`), ce qui permet de stocker des commandes dans une file d'attente pour les exécuter plus tard, de les empiler dans un historique pour implémenter un système d'annulation (undo/redo), ou de les regrouper en « macro-commandes » qui en exécutent plusieurs à la suite. En Java, l'interface `Runnable` est d'ailleurs un exemple quasi parfait du pattern Command, avec sa méthode `run()` jouant le rôle d'`execute()`.

## Pourquoi c'est utile
Dès que ton application a besoin d'annuler une action (undo), de rejouer une séquence d'actions, de journaliser ce qui a été fait pour un audit, ou de différer l'exécution d'une opération (file d'attente de tâches), le pattern Command te donne une structure uniforme pour traiter toute action comme une donnée manipulable, plutôt que comme un simple appel de fonction qui disparaît une fois exécuté.

## Ressources
- 📰 [Commande](https://refactoring.guru/fr/design-patterns/command) — Refactoring Guru (FR), ~9 min de lecture
- 📰 [Command Design Pattern in Java](https://dotnettutorials.net/lesson/command-design-pattern-in-java/) — Dot Net Tutorials (EN), ~10 min de lecture
- 🔗 [Intro to Writing Undo/Redo Systems in JavaScript](https://medium.com/fbbd/intro-to-writing-undo-redo-systems-in-javascript-af17148a852b) — Quinn Branscombe, Medium (EN), ~6 min de lecture

## Exemple ou mini-exercice
Implémente un éditeur de texte minimaliste avec annulation, en encapsulant chaque action dans une commande :
```java
interface Commande {
    void executer();
    void annuler();
}

class CommandeAjouterTexte implements Commande {
    private Document doc;
    private String texte;

    public void executer() { doc.ajouter(texte); }
    public void annuler() { doc.retirer(texte.length()); }
}
```
Maintiens une pile de commandes exécutées (`List<Commande> historique`). À chaque action, ajoute la commande à l'historique après l'avoir exécutée ; pour annuler, appelle `annuler()` sur la dernière commande de l'historique et retire-la de la pile.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
