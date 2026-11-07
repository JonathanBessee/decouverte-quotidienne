# Le pattern Outbox (Transactional Outbox)

> Samedi 7 novembre 2026 · Architecture logicielle · Semaine 45

## En 5 lignes
Dans une architecture orientée événements ou en microservices, un problème classique se pose : comment garantir qu'un événement est bien publié sur un bus de messages (Kafka, RabbitMQ...) si et seulement si la transaction en base de données qui l'accompagne a réussi ? Par exemple, « enregistrer une commande » et « publier l'événement CommandeCréée » doivent réussir ou échouer ensemble, jamais l'un sans l'autre — sinon on obtient soit une commande enregistrée dont personne n'est informé, soit un événement publié pour une commande qui n'existe finalement pas. Le pattern Outbox résout ce problème sans transaction distribuée coûteuse : au lieu de publier directement l'événement sur le bus, on l'écrit dans une table « outbox » dédiée, au sein de la même transaction locale que l'écriture métier — une simple transaction SQL classique, atomique par nature. Un processus séparé (un relai qui interroge périodiquement la table, ou un outil de Change Data Capture comme Debezium qui lit directement le journal de transactions de la base) lit ensuite cette table et publie réellement les événements vers le bus de messages, garantissant que rien n'est jamais perdu ni dupliqué de façon incohérente.

## Pourquoi c'est utile
Dès que ton système doit à la fois modifier son état en base de données et notifier le reste du système de ce changement via un événement, le pattern Outbox t'évite le piège classique où l'écriture en base réussit mais la publication de l'événement échoue (ou l'inverse) : en les rendant atomiques grâce à une seule transaction locale, tu obtiens la cohérence d'une transaction distribuée sans en payer la complexité ni les performances dégradées.

## Ressources
- 🎬 [The Transactional Outbox Pattern](https://developer.confluent.io/courses/microservices/the-transactional-outbox-pattern/) — Confluent Developer, cours « Designing Event-Driven Microservices » (EN), ~6 min
- 📰 [Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox) — microservices.io, Chris Richardson (EN), ~10 min de lecture
- 🔗 [Revisiting the Outbox Pattern](https://www.morling.dev/blog/revisiting-the-outbox-pattern/) — Gunnar Morling (EN), ~10 min de lecture

## Exemple ou mini-exercice
Illustre le principe avec une table outbox minimaliste en SQL :
```sql
BEGIN;

INSERT INTO commandes (id, client_id, montant, statut)
VALUES (42, 7, 59.90, 'creee');

INSERT INTO outbox (id, type_evenement, payload, publie)
VALUES (gen_random_uuid(), 'CommandeCreee',
        '{"commande_id": 42, "client_id": 7, "montant": 59.90}', false);

COMMIT;
```
Les deux écritures (la commande et l'événement en attente) réussissent ou échouent ensemble, dans la même transaction. Conçois ensuite, en pseudo-code, le processus séparé (un simple job qui tourne toutes les quelques secondes) qui doit lire les lignes de `outbox` où `publie = false`, les envoyer sur un bus de messages, puis marquer `publie = true` — en réfléchissant à ce qui doit se passer si la publication réussit mais que la mise à jour de `publie` échoue juste après.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
