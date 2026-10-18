# Approfondissement — Le pattern Saga

> Dimanche 18 octobre 2026 · Approfondissement (Code & ingénierie logicielle) · Semaine 42
> Fiche d'origine : [6-samedi-architecture-saga.md](6-samedi-architecture-saga.md)

Aucune fiche code n'a été cochée `⭐` cette semaine. Parmi les six sujets abordés (les generics TypeScript, ripgrep, EditorConfig, le SRP, le pattern Builder, le pattern Saga), c'est le pattern Saga qui offre le plus de profondeur à creuser : c'est un sujet d'architecture distribuée à part entière, avec un livre de référence dédié, des implémentations réelles documentées et des pièges bien identifiés. C'est donc celui-ci qui est approfondi ici.

## Rappel express
Le pattern Saga décompose une opération métier qui traverse plusieurs microservices en une séquence d'étapes locales, chacune dotée d'une transaction de compensation pour annuler son effet en cas d'échec ultérieur. On distingue la Saga orchestrée (un coordinateur central dirige les étapes) de la Saga chorégraphiée (chaque service réagit aux événements des autres sans coordinateur central).

## Plan d'exploration

### 1. Le principe de compensation
Notions clés : pourquoi une transaction ACID classique est impossible entre plusieurs bases de données indépendantes, le rôle de la transaction de compensation comme « rollback métier » plutôt que technique.
Ressource : [Pattern: Saga](https://microservices.io/patterns/data/saga.html) — microservices.io, Chris Richardson (EN), ~10 min de lecture.

### 2. Orchestration vs chorégraphie
Notions clés : les compromis entre un coordinateur central explicite (plus facile à suivre mais point de couplage) et une coordination par événements décentralisée (plus découplée mais plus difficile à tracer globalement).
Ressource : [Saga distributed transactions pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga) — Azure Architecture Center (EN), ~8 min de lecture.

### 3. Mise en œuvre et retours d'expérience
Notions clés : la gestion de la cohérence éventuelle (eventual consistency) pendant l'exécution de la Saga, la nécessité de rendre chaque étape idempotente pour supporter les retries.
Ressource : [Data Consistency in Microservices Using Sagas](https://www.infoq.com/presentations/saga-microservices) — Chris Richardson, QCon SF 2017, InfoQ (EN, inscription gratuite requise), ~52 min.

## Pour aller vraiment loin
- 📖 *Microservices Patterns*, Chris Richardson, Manning, 2018 — le chapitre 4, « Managing transactions with sagas », est la référence la plus complète et détaillée sur le sujet, avec des exemples en Java.
- 📰 [Managing data consistency in a microservice architecture using Sagas](https://microservices.io/) (série d'articles en deux parties, microservices.io, 2019) — approfondissement structuré au-delà de la conférence QCon (EN).
- 🔗 [Building a serverless distributed application using a saga orchestration pattern](https://aws.amazon.com/blogs/compute/) — AWS Compute Blog, Anitha Deenadayalan — étude de cas réelle d'implémentation avec AWS Step Functions, Lambda et DynamoDB, gratuite.

## Sujets voisins
1. Le pattern Outbox transactionnel, qui garantit l'atomicité entre une écriture en base de données et la publication de l'événement correspondant.
2. Les moteurs de workflow dédiés (Temporal, Camunda, AWS Step Functions), qui offrent une infrastructure prête à l'emploi pour implémenter des Sagas sans tout coder à la main.
3. Le débat plus large orchestration vs chorégraphie d'événements, qui dépasse le cadre des Sagas et touche toute architecture event-driven.

## Mini-projet
Étends le mini-projet de la fiche d'origine (Saga « Passer une commande » avec `ReserverStock`, `EncaisserPaiement`, `ExpedierColis`) en ajoutant la gestion des retries : si `EncaisserPaiement` échoue pour une raison transitoire (timeout réseau), réessaie l'étape jusqu'à 3 fois avant de déclencher la compensation. Assure-toi que chaque étape est idempotente (relancer `ReserverStock` deux fois avec le même identifiant de commande ne doit pas réserver le stock deux fois), condition indispensable pour que les retries soient sûrs.

## Ma synthèse


---
- [ ] 💛 Favori
