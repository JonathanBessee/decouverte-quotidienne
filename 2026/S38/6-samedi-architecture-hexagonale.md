# L'architecture hexagonale (ports & adapters)

> Samedi 19 septembre 2026 · Architecture logicielle · Semaine 38

## En 5 lignes
Proposée par Alistair Cockburn en 2005, l'architecture hexagonale place le cœur métier de l'application (le domaine, les règles business) au centre, complètement isolé de tout ce qui est extérieur — base de données, framework web, file d'attente, API tierce. Ce cœur définit ses besoins sous forme d'interfaces qu'on appelle des ports (« j'ai besoin de sauvegarder une commande », « j'ai besoin d'envoyer une notification »), sans jamais savoir comment ils seront concrètement remplis. Les adapters sont les implémentations concrètes de ces ports : un adapter PostgreSQL et un adapter MongoDB peuvent implémenter le même port de persistance sans que le domaine n'en sache rien, de même qu'un adapter REST et un adapter CLI peuvent tous deux piloter le même cas d'usage. Le nom « hexagonal » ne veut rien dire de spécial sur le nombre six : c'est juste une forme pratique pour dessiner plusieurs faces (ports) autour d'un noyau, sans donner l'impression fausse d'un empilement de couches strictement linéaire comme dans l'architecture en couches classique. Le principe clé reste l'inversion de dépendance : c'est l'infrastructure qui dépend du domaine, jamais l'inverse.

## Pourquoi c'est utile
Un domaine isolé de cette façon se teste unitairement sans base de données ni serveur HTTP, et surtout se laisse remplacer pièce par pièce (changer de base de données, migrer d'un framework à un autre, ajouter une interface CLI à côté de l'API web) sans jamais toucher à la logique métier elle-même.

## Ressources
- 🎬 [Architecture Hexagonale : Comprendre enfin ce concept clé !](https://www.youtube.com/watch?v=uEN9hw4KV5Y) — YouTube (FR), ~15 min
- 📰 [L'Architecture Hexagonale : principes, avantages & implémentation](https://www.numendo.com/blog/back/architecture-hexagonale-principes-avantages-et-implementation-pratique/) — Numendo (FR), ~12 min de lecture
- 🔗 [Hexagonal architecture](https://alistair.cockburn.us/hexagonal-architecture) — Alistair Cockburn, article original (EN), ~10 min

## Exemple ou mini-exercice
Prends une fonction de ton code qui appelle directement une bibliothèque externe ou une requête SQL au milieu de la logique métier. Extrais cet appel derrière une interface (le port), puis écris l'implémentation concrète (l'adapter) séparément : le domaine ne doit plus importer la bibliothèque externe nulle part.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
