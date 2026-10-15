# Le principe de responsabilité unique (SRP)

> Jeudi 15 octobre 2026 · Conception orientée objet · Semaine 42

## En 5 lignes
Premier des cinq principes SOLID formulés par Robert C. Martin (« Uncle Bob »), le principe de responsabilité unique énonce qu'une classe ne devrait avoir qu'une seule raison de changer. Attention au contresens courant : ça ne veut pas dire qu'une classe ne doit faire « qu'une seule chose » au sens naïf, mais que toutes ses responsabilités doivent être liées à un même acteur ou un même contexte métier qui en demanderait l'évolution. Une classe `Employe` qui calcule à la fois la paie, génère un rapport PDF et sauvegarde en base de données a en réalité trois raisons de changer : une modification des règles de calcul de paie, un changement de mise en page du rapport, ou un changement de système de stockage — trois acteurs différents (le service RH, le service communication, l'équipe infra) peuvent chacun demander une modification indépendante.

## Pourquoi c'est utile
Dès qu'une classe devient difficile à faire évoluer parce que la toucher pour une raison risque de casser un comportement complètement différent, c'est le signe qu'elle cumule plusieurs responsabilités qui devraient être séparées — ce qui permet ensuite de modifier, tester et faire évoluer chacune indépendamment des autres.

## Ressources
- 📰 [The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html) — Robert C. Martin, Clean Coder Blog (EN), ~8 min de lecture
- 📰 [Single Responsibility Principle in Java](https://www.baeldung.com/java-single-responsibility-principle) — Baeldung (EN), ~8 min de lecture
- 🔗 [Learning Single Responsibility Principle by Example](https://dev.to/codbugs/learning-single-responsibility-principle-by-example-593d) — DEV Community (EN), ~6 min de lecture — exemple concret de refactoring avant/après

## Exemple ou mini-exercice
Repère la classe « à tout faire » et sépare ses responsabilités :
```java
class Employe {
    double calculerPaie() { /* règles métier de paie */ }
    void genererRapportPdf() { /* mise en page */ }
    void sauvegarderEnBase() { /* accès base de données */ }
}
```
Éclate-la en trois classes, chacune avec une seule raison de changer :
```java
class CalculateurPaie {
    double calculer(Employe e) { /* ... */ }
}
class GenerateurRapportEmploye {
    void genererPdf(Employe e) { /* ... */ }
}
class DepotEmploye {
    void sauvegarder(Employe e) { /* ... */ }
}
```
Demande-toi, pour chaque méthode de ta propre classe « à tout faire », quel acteur ou quelle équipe en demanderait la modification — si les réponses diffèrent, c'est un signal à séparer.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
