# Le pattern matching structurel (match/case)

> Lundi 23 novembre 2026 · Langage & écosystème · Semaine 48

## En 5 lignes
Introduit dans Python 3.10, le pattern matching structurel permet de décomposer et de tester directement la structure d'une donnée — pas seulement sa valeur — avec une syntaxe `match`/`case` bien plus puissante qu'un simple `if/elif` ou qu'un `switch` classique d'autres langages. On peut matcher des types (`case int()`), déstructurer des listes, tuples ou dictionnaires directement dans le motif (`case [x, y]` capture les deux éléments d'une liste de longueur 2), et combiner des conditions avec des gardes (`case Point(x, y) if x == y`). Le motif `case _` joue le rôle du `default` d'un `switch` classique, en capturant tout le reste. Cette fonctionnalité va donc bien au-delà d'une simple syntaxe alternative : elle permet d'exprimer en une seule instruction ce qui demanderait, en Python classique, plusieurs lignes de vérifications de type et d'extraction manuelle de valeurs.

## Pourquoi c'est utile
Dès que ton code doit réagir différemment selon la forme précise d'une donnée reçue (un message JSON désérialisé qui peut avoir plusieurs structures possibles, une commande utilisateur découpée en plusieurs mots, un résultat d'API qui varie selon son type), le pattern matching structurel te permet d'exprimer directement « si cette donnée a cette forme précise, fais ceci » sans écrire de vérifications manuelles de type ni d'extractions d'index fastidieuses — le code devient à la fois plus court et plus proche de ton intention réelle.

## Ressources
- 🎬 [Pattern Matching in Python](https://pyvideo.org/europython-2021/pattern-matching-in-python.html) — Daniel Moisset, EuroPython 2021 (EN), ~29 min
- 📰 [PEP 636 – Structural Pattern Matching: A Tutorial](https://peps.python.org/pep-0636/) — Python Software Foundation, Daniel F. Moisset (EN), ~25 min de lecture
- 🔗 [Structural Pattern Matching in Python](https://realpython.com/python-match-case/) — Bartosz Zaczyński, Real Python (EN), ~25 min de lecture

## Exemple ou mini-exercice
Compare la vérification manuelle classique et le pattern matching structurel sur une commande découpée en mots :
```python
commande = ["aller", "nord"]

# Avant Python 3.10 : vérifications manuelles
if len(commande) == 2 and commande[0] == "aller":
    direction = commande[1]
    print(f"Déplacement vers {direction}")
elif len(commande) == 1 and commande[0] == "inventaire":
    print("Affichage de l'inventaire")

# Avec le pattern matching structurel
match commande:
    case ["aller", direction]:
        print(f"Déplacement vers {direction}")
    case ["inventaire"]:
        print("Affichage de l'inventaire")
    case ["prendre", objet] if objet in ("clé", "épée"):
        print(f"Tu ramasses : {objet}")
    case _:
        print("Commande inconnue")
```
Ajoute maintenant un `case` supplémentaire qui matche une commande `["attaquer", cible]` uniquement lorsque `cible` fait partie d'une liste d'ennemis connus, en utilisant une garde `if`.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
