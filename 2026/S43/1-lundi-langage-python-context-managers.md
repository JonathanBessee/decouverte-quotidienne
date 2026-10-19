# Les context managers Python et le mot-clé `with`

> Lundi 19 octobre 2026 · Langage & écosystème (Python) · Semaine 43

## En 5 lignes
Un context manager est un objet Python qui garantit qu'une ressource (fichier, connexion réseau, verrou) est correctement nettoyée, même en cas d'erreur, via le mot-clé `with`. Au lieu d'écrire `f = open("fichier.txt")` puis d'espérer appeler `f.close()` même si une exception survient entre les deux, `with open("fichier.txt") as f:` garantit que `f.close()` sera appelé automatiquement à la sortie du bloc, qu'il se termine normalement ou par une exception. Techniquement, ça repose sur le « protocole context manager » : un objet qui définit une méthode `__enter__()` (exécutée à l'entrée du bloc `with`) et une méthode `__exit__()` (exécutée à la sortie, même en cas d'erreur). Le module `contextlib` fournit aussi un décorateur `@contextmanager` qui permet d'écrire un context manager sous forme de simple fonction génératrice, sans avoir à définir une classe complète avec ces deux méthodes.

## Pourquoi c'est utile
Dès que ton code manipule une ressource qui doit être explicitement libérée (fichier, connexion base de données, verrou de concurrence), le `with` élimine la classe de bugs la plus fréquente sur ce sujet — oublier de libérer la ressource dans un chemin d'erreur imprévu — sans avoir à multiplier les blocs `try/finally`.

## Ressources
- 🎬 [Python Tutorial: Context Managers - Efficiently Managing Resources](https://www.youtube.com/watch?v=-aKFBoZpiqA) — Corey Schafer (EN), ~14 min
- 📰 [contextlib — Utilities for with-statement contexts](https://docs.python.org/3/library/contextlib.html) — documentation officielle Python 3 (EN), ~10 min de lecture
- 🔗 [Python's with Statement: Manage External Resources Safely](https://realpython.com/python-with-statement/) — Real Python (EN), ~15 min de lecture

## Exemple ou mini-exercice
Remplace ce code fragile qui risque de ne jamais fermer le fichier en cas d'erreur :
```python
f = open("donnees.txt")
contenu = f.read()  # si ça lève une exception, f.close() n'est jamais appelé
f.close()
```
par :
```python
with open("donnees.txt") as f:
    contenu = f.read()
# f est automatiquement fermé ici, même si une exception a eu lieu
```
Crée ensuite ton propre context manager avec `@contextmanager`, qui chronomètre l'exécution d'un bloc de code :
```python
from contextlib import contextmanager
import time

@contextmanager
def chronometre(nom):
    debut = time.time()
    yield
    print(f"{nom} : {time.time() - debut:.3f}s")

with chronometre("calcul"):
    somme = sum(range(1_000_000))
```

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
