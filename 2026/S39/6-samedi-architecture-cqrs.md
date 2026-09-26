# CQRS (Command Query Responsibility Segregation)

> Samedi 26 septembre 2026 · Architecture logicielle · Semaine 39

## En 5 lignes
CQRS part d'un principe simple posé par Bertrand Meyer (le CQS, Command Query Separation) : une méthode devrait soit modifier l'état du système (une commande), soit renvoyer une donnée (une requête), jamais les deux à la fois. CQRS pousse cette séparation au niveau de l'architecture entière : au lieu d'un seul modèle qui gère à la fois les écritures et les lectures, on construit deux modèles distincts — un modèle de commande, optimisé pour valider et appliquer les règles métier lors des écritures, et un modèle de requête, optimisé uniquement pour restituer des données rapidement, souvent dans une forme déjà « aplatie » et prête à afficher. Les deux modèles peuvent même reposer sur des bases de données différentes, synchronisées de façon asynchrone. C'est un changement radical par rapport au CRUD classique (une seule table, un seul modèle pour tout), et ça s'articule naturellement avec l'event sourcing et le pattern Observer vu vendredi : chaque commande peut émettre un événement, que le modèle de lecture écoute pour se mettre à jour.

## Pourquoi c'est utile
Quand un système a des besoins de lecture et d'écriture très différents (beaucoup plus de lectures que d'écritures, ou des règles métier complexes à l'écriture mais un affichage simple à la lecture), séparer les deux permet d'optimiser chaque côté indépendamment — sans que la complexité de l'un ne vienne polluer l'autre.

## Ressources
- 🎬 [Comprendre l'architecture CQRS avec le langage Java, une vidéo de Nadia Humbert-Labeaumaz](https://alm.developpez.com/actu/104604/Comprendre-l-architecture-Command-Query-Responsibility-Segregation-CQRS-avec-le-langage-Java-une-video-de-Nadia-Humbert-Labeaumaz/) — Developpez.com / Crafties (FR), ~15 min
- 📰 [CQRS pattern](https://blog.eleven-labs.com/fr/cqrs-pattern/) — Eleven Labs (FR), ~10 min de lecture
- 🔗 [Command Query Responsibility Segregation](https://www.mathieueveillard.com/blog/command-query-responsibility-segregation) — Mathieu Eveillard (FR), ~10 min

## Exemple ou mini-exercice
Prends un endpoint ou une méthode de ton code qui à la fois modifie une donnée et retourne un résultat enrichi (par exemple `creerCommande()` qui insère en base ET retourne la commande complète avec ses relations chargées). Sépare-la en deux : une commande `creerCommande()` qui ne retourne rien (ou juste un identifiant), et une requête séparée `obtenirCommande(id)` appelée ensuite si l'appelant a besoin du détail.

## Mes 3 points retenus
1. Gagner en flexibilité et en scalabilité.
2. A combiner avec de l'event sourcing (stocker tous les events en base de données)
3. Se combine très bien avec la partie métier du DDD.

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [x] 💛 Favori
