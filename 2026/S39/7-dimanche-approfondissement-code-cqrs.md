# Approfondissement : CQRS

> Dimanche 27 septembre 2026 · Approfondissement (code) · Semaine 39
> Fiche d'origine : [CQRS (Command Query Responsibility Segregation)](6-samedi-architecture-cqrs.md)

*Aucune fiche code de la semaine n'avait de case ⭐ cochée — j'ai choisi CQRS parce que c'est aussi la dernière fiche que tu as mise en favori 💛, et que tes propres notes y mentionnaient déjà l'event sourcing et le DDD comme prolongements naturels.*

## Rappel express
CQRS sépare le modèle qui gère les écritures (les commandes, qui valident et appliquent les règles métier) du modèle qui gère les lectures (les requêtes, optimisées pour restituer des données rapidement), les deux pouvant même reposer sur des bases de données différentes. C'est une généralisation, à l'échelle de toute une architecture, du principe plus ancien de Command Query Separation. Tes propres notes soulignaient déjà ses deux compagnons naturels : l'event sourcing et le Domain-Driven Design.

## Plan d'exploration

### 1. Le principe fondateur : Command Query Separation (CQS)
Avant CQRS, il y a CQS, un principe posé par Bertrand Meyer (créateur du langage Eiffel) au niveau d'une simple méthode : une méthode devrait soit être une commande qui modifie l'état, soit une requête qui renvoie une donnée, jamais les deux à la fois — poser une question ne devrait jamais changer la réponse. CQRS applique ce même principe, mais à l'échelle de toute une architecture plutôt qu'à une seule méthode.
- **Notions clés** : Command Query Separation (CQS), effet de bord, transparence référentielle.
- **Ressource** : [Command–query separation](https://en.wikipedia.org/wiki/Command%E2%80%93query_separation) — Wikipedia (EN), ~8 min.

### 2. L'event sourcing, le compagnon naturel de CQRS
Plutôt que de stocker seulement l'état courant d'une donnée (le solde d'un compte, par exemple), l'event sourcing enregistre chaque événement qui a mené à cet état (« dépôt de 500 € », « virement reçu de 700 € », « achat de 200 € ») de façon immuable et séquentielle. L'état courant se reconstruit alors en « rejouant » tous les événements — ce qui donne un historique complet et auditable de tout ce qui s'est passé, exactement le genre de modèle d'écriture riche que le côté « commande » de CQRS aime piloter.
- **Notions clés** : événement immuable, rejeu (replay), historisation complète, projection.
- **Ressource** : [Event Sourcing : comprendre les bases d'un système évènementiel](https://blog.engineering.publicissapient.fr/2017/01/16/event-sourcing-comprendre-les-bases-dun-systeme-evenementiel/) — Publicis Sapient Engineering (FR), ~12 min.

### 3. CQRS et Domain-Driven Design : les deux visages d'une même architecture
Dans une architecture DDD, le modèle de commande de CQRS s'incarne naturellement dans les agrégats (le regroupement d'objets métier qui garantit la cohérence à l'écriture), tandis que le modèle de requête peut s'affranchir complètement du langage du domaine pour privilégier des vues optimisées pour l'affichage. C'est cette même articulation qui permettait, dans la fiche sur l'architecture hexagonale, de brancher plusieurs adapters de lecture différents sans jamais toucher au domaine.
- **Notions clés** : agrégat, bounded context, modèle de lecture vs modèle d'écriture, langage ubiquitaire.
- **Ressource** : [CQRS, l'architecture aux deux visages](https://blog.octo.com/cqrs-larchitecture-aux-deux-visages-partie2) — OCTO Talks (FR), ~15 min.

## Pour aller vraiment loin
- 📖 *Implementing Domain-Driven Design* — Vaughn Vernon (EN), la référence pour appliquer concrètement DDD, agrégats et CQRS ensemble
- 💻 [Guide francophone du Domain-Driven Design](https://github.com/tanguychenier/domain-driven-design) — GitHub (FR), couvre langage ubiquitaire, bounded contexts, agrégats, CQRS et event sourcing dans un seul guide pratique

## Sujets voisins
1. Le pattern Saga, pour coordonner des transactions distribuées entre plusieurs agrégats ou microservices
2. Le Domain-Driven Design tactique complet (entités, agrégats, repositories, services de domaine)
3. Les bases de données orientées événements (Event Store, ou Kafka utilisé comme journal d'événements)

## Mini-projet
Prends une petite API CRUD existante (ou imagine un compte bancaire simple : dépôt, retrait, consultation du solde). Sépare-la en CQRS : une commande `deposer(montant)` / `retirer(montant)` qui ne fait qu'enregistrer un événement dans une liste en mémoire (pas de solde stocké directement), et une requête `consulterSolde()` qui reconstruit le solde en rejouant tous les événements enregistrés jusqu'ici.

## Ma synthèse

---
- [ ] 💛 Favori
