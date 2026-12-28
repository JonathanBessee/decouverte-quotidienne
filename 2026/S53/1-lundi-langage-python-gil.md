# Le GIL (Global Interpreter Lock) en Python

> Lundi 28 décembre 2026 · Langage & écosystème · Semaine 53

## En 5 lignes
Le GIL (Global Interpreter Lock) est un verrou global présent dans CPython, l'implémentation de référence de Python, qui empêche plusieurs threads Python natifs de s'exécuter en parallèle sur plusieurs cœurs de processeur au sein d'un même processus — même sur une machine disposant de nombreux cœurs disponibles. Concrètement, un seul thread à la fois peut exécuter du bytecode Python, quel que soit le nombre de threads créés et le nombre de cœurs physiques présents sur la machine. Ce verrou n'affecte pas de la même façon tous les types de programmes : le code limité par des opérations d'entrées/sorties (lire un fichier, attendre une réponse réseau) continue de bénéficier du multithreading, car le GIL est relâché pendant ces opérations d'attente ; en revanche, le code limité par le calcul (CPU-bound) ne tire généralement aucun bénéfice de plusieurs threads Python, puisqu'un seul peut réellement progresser à la fois. Depuis la PEP 703, acceptée pour Python 3.13, la communauté Python travaille activement à rendre ce verrou optionnel grâce à un mode expérimental dit « free-threaded », qui permet enfin une vraie parallélisation des threads CPU-bound.

## Pourquoi c'est utile
Comprendre le GIL évite une erreur de conception fréquente : utiliser le multithreading Python pour accélérer un calcul intensif (traitement d'image, calcul numérique pur) sans gain de performance réel, alors que la bonne solution dans ce cas consiste à utiliser le multiprocessing (plusieurs processus séparés, chacun avec son propre GIL) ou à déléguer le calcul à une bibliothèque qui relâche le GIL en interne (NumPy, par exemple) ; à l'inverse, le multithreading reste parfaitement adapté pour des tâches dominées par l'attente d'entrées/sorties, comme un serveur web qui gère de nombreuses connexions simultanées.

## Ressources
- 🎬 [Multithreaded Python without the GIL](https://pyvideo.org/europython-2022/multithreaded-python-without-the-gil.html) — Sam Gross, keynote EuroPython 2022 (EN), ~53 min
- 📰 [Python support for free threading](https://docs.python.org/3/howto/free-threading-python.html) — documentation officielle CPython (EN), ~12 min de lecture
- 🔗 [PEP 703 – Making the Global Interpreter Lock Optional in CPython](https://peps.python.org/pep-703/) — Sam Gross (EN), ~25 min de lecture

## Exemple ou mini-exercice
Compare le comportement du GIL sur une tâche CPU-bound avec des threads puis des processus :
```python
import threading
import multiprocessing
import time

def calcul_intensif():
    total = 0
    for i in range(50_000_000):
        total += i
    return total

# Avec des threads : pas d'accélération réelle à cause du GIL
debut = time.time()
threads = [threading.Thread(target=calcul_intensif) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print(f"Threads : {time.time() - debut:.2f}s")

# Avec des processus : chaque processus a son propre GIL, vraie parallélisation
debut = time.time()
processus = [multiprocessing.Process(target=calcul_intensif) for _ in range(4)]
for p in processus: p.start()
for p in processus: p.join()
print(f"Processus : {time.time() - debut:.2f}s")
```
Lance ce script sur ta machine et observe que la version à base de processus est nettement plus rapide que celle à base de threads sur cette tâche purement calculatoire, alors que l'inverse se produirait si `calcul_intensif` passait son temps à attendre une réponse réseau plutôt qu'à calculer.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
