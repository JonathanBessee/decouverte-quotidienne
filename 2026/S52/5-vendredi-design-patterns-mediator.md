# Le pattern Mediator

> Vendredi 25 décembre 2026 · Design Patterns · Semaine 52

## En 5 lignes
Le pattern Mediator encapsule la façon dont un ensemble d'objets interagissent entre eux dans un objet médiateur central, plutôt que de laisser chaque objet référencer et appeler directement tous les autres objets avec lesquels il doit communiquer. Sans médiateur, un ensemble d'objets qui doivent tous potentiellement communiquer entre eux forme rapidement un réseau de dépendances en étoile très dense (chaque composant connaît tous les autres), ce qui rend le système entier fragile : ajouter un seul nouveau composant oblige à modifier potentiellement tous les composants existants pour qu'ils sachent interagir avec lui. L'exemple classique est une boîte de dialogue d'interface graphique composée d'un champ de texte, d'une case à cocher et d'un bouton : plutôt que chaque composant appelle directement les autres (« si la case est cochée, active le bouton »), chacun notifie simplement le médiateur d'un changement d'état, et c'est le médiateur seul qui connaît la logique d'interaction entre tous les composants.

## Pourquoi c'est utile
En centralisant la logique d'interaction dans un seul médiateur, chaque composant individuel n'a plus besoin de connaître l'existence ni le fonctionnement interne des autres composants avec lesquels il interagit indirectement ; ajouter, retirer ou modifier le comportement d'un composant ne nécessite alors de toucher qu'au médiateur et à ce composant lui-même, jamais à l'ensemble des autres composants du système.

## Ressources
- 🎬 [The Mediator Pattern Explained and Implemented in Java](https://www.youtube.com/watch?v=35D5cBosD4c) — Geekific (EN), ~5 min
- 📰 [Mediator](https://refactoring.guru/design-patterns/mediator) — Refactoring Guru, Alexander Shvets (EN), ~11 min de lecture
- 🔗 [mediator](https://github.com/iluwatar/java-design-patterns/tree/master/mediator) — dépôt java-design-patterns, iluwatar (EN), ~8 min de lecture

## Exemple ou mini-exercice
Une boîte de dialogue simplifiée où les composants communiquent via un médiateur plutôt qu'entre eux :
```python
class MediateurDialogue:
    def __init__(self):
        self.case_a_cocher = None
        self.bouton_valider = None

    def notifier(self, emetteur, evenement):
        if emetteur == self.case_a_cocher and evenement == "changement":
            self.bouton_valider.activer(self.case_a_cocher.est_coche)

class CaseACocher:
    def __init__(self, mediateur):
        self.mediateur = mediateur
        self.est_coche = False

    def cocher(self):
        self.est_coche = True
        self.mediateur.notifier(self, "changement")

class BoutonValider:
    def activer(self, actif: bool):
        print("Bouton activé" if actif else "Bouton désactivé")

mediateur = MediateurDialogue()
case = CaseACocher(mediateur)
bouton = BoutonValider()
mediateur.case_a_cocher = case
mediateur.bouton_valider = bouton

case.cocher()  # affiche "Bouton activé" — CaseACocher ne connaît jamais BoutonValider directement
```
Essaie d'ajouter un troisième composant, par exemple `ChampTexte`, dont la saisie doit aussi influencer l'activation du bouton : seule la méthode `notifier` du médiateur a besoin d'être modifiée, ni `CaseACocher` ni `BoutonValider` ne changent.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
