# Le principe GRASP Information Expert

> Jeudi 17 décembre 2026 · Conception orientée objet · Semaine 51

## En 5 lignes
Information Expert est l'un des neuf principes GRASP (General Responsibility Assignment Software Patterns) formalisés par Craig Larman dans son livre *Applying UML and Patterns*, qui répondent tous à la même question fondamentale de la conception orientée objet : à quelle classe attribuer telle ou telle responsabilité ? Le principe Information Expert répond simplement : à la classe qui possède déjà l'information nécessaire pour l'accomplir. Plutôt que de centraliser une logique métier dans une classe « gestionnaire » externe qui devrait exposer publiquement les données internes d'une autre classe via des getters pour pouvoir les manipuler, on confie directement la responsabilité à la classe qui détient ces données. Ce principe rejoint directement le couplage et la cohésion déjà abordés dans une fiche précédente de ce carnet : en gardant la logique au plus près des données qu'elle manipule, la cohésion de chaque classe augmente naturellement, et le couplage entre classes diminue puisque moins de données internes ont besoin d'être exposées à l'extérieur.

## Pourquoi c'est utile
Sans ce principe, le code a tendance à dériver vers des classes « service » ou « manager » surchargées, qui orchestrent la logique métier en interrogeant sans cesse l'état interne d'autres objets via des getters publics (le symptôme classique du modèle de domaine anémique déjà traité dans ce carnet) ; en confiant chaque calcul ou décision à la classe qui possède réellement l'information nécessaire, le code devient plus facile à faire évoluer, car la logique et les données qu'elle utilise restent toujours au même endroit.

## Ressources
- 🎬 [Object Oriented Design 10](https://www.youtube.com/watch?v=9Y2mZger8kE) — Derek Banas (EN), ~21 min
- 📰 [GRASP (object-oriented design)](https://en.wikipedia.org/wiki/GRASP_(object-oriented_design)) — Wikipédia (EN), ~10 min de lecture
- 🔗 [GRASP Cheat Sheet](https://cheatography.com/asminog/cheat-sheets/grasp/) — Cheatography (EN), ~4 min de lecture

## Exemple ou mini-exercice
Compare deux façons de calculer le total d'une commande :
```python
# Sans Information Expert : une classe externe interroge les données internes
class GestionnaireCommande:
    def calculer_total(self, commande):
        total = 0
        for ligne in commande.get_lignes():  # getter public exposant l'interne
            total += ligne.get_prix() * ligne.get_quantite()
        return total

# Avec Information Expert : la classe qui possède les données calcule elle-même
class LigneCommande:
    def __init__(self, prix, quantite):
        self.prix = prix
        self.quantite = quantite

    def sous_total(self):
        return self.prix * self.quantite

class Commande:
    def __init__(self, lignes: list[LigneCommande]):
        self.lignes = lignes

    def total(self):
        return sum(ligne.sous_total() for ligne in self.lignes)
```
Dans la seconde version, ni `LigneCommande` ni `Commande` n'ont besoin d'exposer leurs champs internes via des getters publics : chacune calcule elle-même ce qu'elle est seule à pouvoir calculer correctement, car elle est la seule à détenir l'information nécessaire.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
