# Le pattern Composite

> Vendredi 11 décembre 2026 · Design Patterns · Semaine 50

## En 5 lignes
Le pattern Composite permet de traiter de manière parfaitement uniforme un objet individuel et une composition arborescente de plusieurs objets similaires, grâce à une interface commune que les deux partagent. L'exemple le plus intuitif est une arborescence de fichiers et de dossiers : un dossier peut contenir des fichiers simples, mais aussi d'autres dossiers, qui eux-mêmes peuvent contenir des fichiers ou des sous-dossiers, et ainsi de suite récursivement. Grâce au Composite, le code qui manipule cette arborescence (calculer une taille totale, afficher un contenu, appliquer une permission) n'a jamais besoin de savoir s'il traite un simple fichier (une « feuille ») ou tout un dossier avec son contenu (un « composite ») : les deux répondent exactement à la même interface, et un composite se contente de déléguer l'opération à chacun de ses enfants, qui peuvent eux-mêmes être des feuilles ou d'autres composites.

## Pourquoi c'est utile
Sans ce pattern, manipuler une structure arborescente oblige généralement à écrire du code qui distingue explicitement, à chaque étape, s'il traite un élément simple ou un groupe d'éléments (avec des conditions `if is_file / if is_folder` dispersées partout) ; le Composite élimine cette distinction côté appelant et rend le code naturellement récursif et extensible — ajouter un nouveau type de feuille ou de composite ne nécessite de modifier aucun code client existant.

## Ressources
- 🎬 [The Composite Pattern Explained and Implemented in Java](https://www.youtube.com/watch?v=rr9TtVomftu) — Geekific (EN), ~6 min
- 📰 [Composite](https://refactoring.guru/design-patterns/composite) — Refactoring Guru, Alexander Shvets (EN), ~9 min de lecture
- 🔗 [composite](https://github.com/iluwatar/java-design-patterns/tree/master/composite) — dépôt java-design-patterns, iluwatar (EN), ~15 min de lecture

## Exemple ou mini-exercice
Une arborescence de fichiers et de dossiers où les deux implémentent la même interface :
```python
from abc import ABC, abstractmethod

class ElementSysteme(ABC):
    @abstractmethod
    def taille(self) -> int: ...

class Fichier(ElementSysteme):
    def __init__(self, nom, poids_octets):
        self.nom = nom
        self.poids_octets = poids_octets

    def taille(self) -> int:
        return self.poids_octets

class Dossier(ElementSysteme):
    def __init__(self, nom):
        self.nom = nom
        self.enfants = []

    def ajouter(self, element: ElementSysteme):
        self.enfants.append(element)

    def taille(self) -> int:
        return sum(enfant.taille() for enfant in self.enfants)

racine = Dossier("projet")
racine.ajouter(Fichier("README.md", 1200))
sous_dossier = Dossier("src")
sous_dossier.ajouter(Fichier("main.py", 3400))
racine.ajouter(sous_dossier)

print(racine.taille())  # 4600 — peu importe la profondeur de l'arborescence
```
Essaie d'ajouter un sous-sous-dossier contenant plusieurs fichiers, sans modifier une seule ligne de la méthode `taille()` : elle fonctionne déjà quelle que soit la profondeur de l'arbre.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
