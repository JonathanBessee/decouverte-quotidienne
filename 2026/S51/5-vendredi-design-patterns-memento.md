# Le pattern Memento

> Vendredi 18 décembre 2026 · Design Patterns · Semaine 51

## En 5 lignes
Le pattern Memento permet de capturer et de sauvegarder l'état interne d'un objet à un instant donné, pour pouvoir le restaurer plus tard, sans jamais exposer publiquement les détails de cet état interne et donc sans violer l'encapsulation. Trois rôles coopèrent : l'« Originator » (l'objet dont on veut sauvegarder l'état) sait créer un « Memento » contenant une copie de son propre état interne, et sait aussi se restaurer à partir d'un Memento qu'on lui redonne ; un « Caretaker » conserve les Memento au fil du temps (par exemple dans une pile pour permettre plusieurs annulations successives), mais sans jamais regarder ni modifier leur contenu, qui lui reste opaque. C'est exactement le mécanisme derrière la fonctionnalité « annuler » (Ctrl+Z) d'un éditeur de texte, les points de sauvegarde d'un jeu vidéo, ou un système de transactions annulables dans une application métier.

## Pourquoi c'est utile
Sans ce pattern, implémenter une fonctionnalité d'annulation oblige souvent soit à exposer tous les champs internes d'un objet pour qu'un code externe puisse les sauvegarder et les restaurer manuellement (ce qui casse l'encapsulation et fragilise l'objet face à tout changement interne futur), soit à dupliquer la logique de sauvegarde dans de multiples endroits du code ; le Memento centralise cette responsabilité dans l'objet lui-même, qui reste seul à savoir comment se sauvegarder et se restaurer correctement.

## Ressources
- 🎬 [Design Patterns: Command/Memento](https://learn.microsoft.com/en-us/shows/Visual-Studio-Toolbox/Design-Patterns-CommandMemento) — Phil Japikse & Robert Green, Visual Studio Toolbox, Microsoft Learn (EN), ~15 min
- 📰 [Memento](https://refactoring.guru/design-patterns/memento) — Refactoring Guru, Alexander Shvets (EN), ~12 min de lecture
- 🔗 [memento](https://github.com/iluwatar/java-design-patterns/tree/master/memento) — dépôt java-design-patterns, iluwatar (EN), ~10 min de lecture

## Exemple ou mini-exercice
Un éditeur de texte simplifié avec fonctionnalité d'annulation :
```python
class Memento:
    def __init__(self, contenu):
        self._contenu = contenu  # accessible seulement par l'Originator

class Editeur:  # l'Originator
    def __init__(self):
        self.contenu = ""

    def ecrire(self, texte):
        self.contenu += texte

    def sauvegarder(self) -> Memento:
        return Memento(self.contenu)

    def restaurer(self, memento: Memento):
        self.contenu = memento._contenu

class HistoriqueAnnulation:  # le Caretaker
    def __init__(self):
        self._historique = []

    def ajouter(self, memento: Memento):
        self._historique.append(memento)

    def annuler_vers(self, editeur: Editeur):
        if self._historique:
            editeur.restaurer(self._historique.pop())

editeur = Editeur()
historique = HistoriqueAnnulation()

historique.ajouter(editeur.sauvegarder())
editeur.ecrire("Bonjour")
historique.ajouter(editeur.sauvegarder())
editeur.ecrire(", le monde !")

historique.annuler_vers(editeur)
print(editeur.contenu)  # "Bonjour" — l'ajout ", le monde !" est annulé
```
Essaie d'ajouter une méthode `refaire()` (redo) à `HistoriqueAnnulation`, qui conserverait les Memento annulés dans une seconde pile pour pouvoir les réappliquer.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
