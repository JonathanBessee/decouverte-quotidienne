# Favoriser la composition à l'héritage

> Jeudi 17 septembre 2026 · Conception orientée objet · Semaine 38

## En 5 lignes
L'héritage modélise une relation « est un » (un `Canard` *est un* `Animal`) : c'est pratique au début, mais il fige une hiérarchie rigide et fige un comportement hérité à la compilation, difficile à changer ensuite. La composition modélise plutôt une relation « a un » (`Canard` *a un* comportement `Voler`) : on assemble un objet à partir de petites briques indépendantes, injectées ou remplacées à volonté, y compris à l'exécution. Le piège classique de l'héritage est le « fragile base class problem » : modifier une classe parente peut casser silencieusement toutes ses classes filles, même des années plus tard. C'est l'un des principes fondateurs du Gang of Four dans *Design Patterns* (1994), et la base de patterns comme Strategy ou Decorator que tu croiseras vendredi. En pratique, ça ne veut pas dire bannir l'héritage, mais le réserver aux vraies relations « est un » stables, et composer dès qu'un comportement doit varier ou être partagé entre classes non apparentées.

## Pourquoi c'est utile
Ce réflexe évite les hiérarchies de classes à rallonge (`Oiseau` → `OiseauQuiVole` → `OiseauQuiVoleEtNage` → …) qui explosent combinatoirement dès qu'un nouveau comportement apparaît, et rend le code testable en isolant chaque comportement dans son propre objet remplaçable.

## Ressources
- 🎬 [Composition over Inheritance Explained using Retro Games!](https://www.youtube.com/watch?v=HNzP1aLAffM) — YouTube (EN), ~12 min
- 📰 [Inheritance and Composition: A Python OOP Guide](https://realpython.com/inheritance-composition-python/) — Real Python (EN), ~25 min de lecture
- 🔗 [Composition over inheritance](https://en.wikipedia.org/wiki/Composition_over_inheritance) — Wikipedia (EN), ~5 min

## Exemple ou mini-exercice
Reprends une classe de ton code (ou imagine `CanardEnCaoutchouc extends Canard`) qui hérite d'un comportement qu'elle ne devrait pas avoir (voler, nager…). Extrais ce comportement dans une petite classe/interface séparée (`ComportementVol`), puis injecte-la dans le constructeur au lieu d'hériter.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
