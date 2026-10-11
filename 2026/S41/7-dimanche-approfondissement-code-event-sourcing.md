# Approfondissement — L'Event Sourcing

> Dimanche 11 octobre 2026 · Approfondissement (Code & ingénierie logicielle) · Semaine 41
> Fiche d'origine : [6-samedi-architecture-event-sourcing.md](6-samedi-architecture-event-sourcing.md)

Aucune fiche code n'a été cochée `⭐` cette semaine. Parmi les six sujets abordés (les records Java, git cherry-pick, direnv, Tell Don't Ask, Factory Method, l'Event Sourcing), c'est l'Event Sourcing qui offre le plus de profondeur à creuser : c'est un changement de paradigme architectural complet, avec des implications concrètes sur le versioning, la scalabilité et le debugging en production. C'est donc celui-ci qui est approfondi ici.

## Rappel express
L'Event Sourcing stocke la séquence complète des événements qui ont mené à un état plutôt que l'état lui-même (`CompteCréé`, `ArgentDéposé`, `ArgentRetiré`), et reconstruit l'état actuel en rejouant ces événements. Souvent combiné avec CQRS, ce pattern donne gratuitement un historique complet et un audit trail de tout changement, mais introduit de nouveaux défis, notamment autour de l'évolution du schéma des événements au fil du temps.

## Plan d'exploration

### 1. Le principe fondamental : rejouer les événements
Notions clés : le flux d'événements immuable et append-only, la reconstruction de l'état par « replay », la différence avec le stockage d'état classique (CRUD).
Ressource : [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) — Martin Fowler (EN), ~12 min de lecture.

### 2. L'implémentation pratique et le couplage avec CQRS
Notions clés : le event store comme source de vérité, les vues matérialisées reconstruites à partir du flux d'événements pour servir les lectures, le rôle d'un change feed ou d'un bus de messages pour propager les événements.
Ressource : [Event Sourcing design pattern](https://learn.microsoft.com/en-us/samples/azure-samples/cosmos-db-design-patterns/event-sourcing/) — Microsoft Learn, exemple Azure Cosmos DB (EN), ~10 min de lecture.

### 3. Le pattern en production à grande échelle
Notions clés : les compromis en situation réelle (volume d'événements, performance du replay, snapshots périodiques pour éviter de rejouer tout l'historique à chaque lecture).
Ressource : [Event Sourcing Core Concepts](https://www.youtube.com/watch?v=HKspPiCGE2E) — CodeOpinion, Derek Comartin (EN), ~12 min.

## Pour aller vraiment loin
- 📖 *Versioning in an Event Sourced System*, Greg Young, Leanpub, 2017 (ebook, ~100 p.) — référence incontournable sur le problème concret le plus délicat de l'Event Sourcing : faire évoluer le schéma des événements sans casser l'historique déjà stocké. Complément : *Implementing Domain-Driven Design*, Vaughn Vernon, Addison-Wesley, 2013 — Event Sourcing traité en annexe A.
- 🎬 [CQRS and Event Sourcing](https://kurrent.io/blog/transcript-of-greg-youngs-talk-at-code-on-the-beach-2014-cqrs-and-event-sourcing) — Greg Young, conférence Code on the Beach 2014 (EN, transcription + vidéo) — la conférence de référence du créateur du terme CQRS appliqué à l'Event Sourcing.
- 🔗 [Event sourcing at Netflix (QCon New York 2017)](https://www.infoq.com/presentations/netflix-scale-event-sourcing) — étude de cas réelle sur l'utilisation d'Event Sourcing (sur Cassandra) pour la fonctionnalité de téléchargement hors ligne ; voir aussi [Mistakes & Recovery with Event Sourcing](https://www.infoq.com/news/2019/07/mistakes-recovery-event-sourcing/) sur les pièges rencontrés en pratique (EN).

## Sujets voisins
1. L'Event-Driven Architecture (architecture pilotée par les événements), dont l'Event Sourcing n'est qu'un cas particulier appliqué à la persistance.
2. Le pattern Saga, pour coordonner des transactions distribuées à travers plusieurs services sans transaction ACID globale.
3. Le Change Data Capture (CDC), qui capture les changements d'une base de données classique pour les transformer en flux d'événements, sans réécrire tout le système en Event Sourcing natif.

## Mini-projet
Implémente un petit « compte bancaire » en Event Sourcing dans le langage de ton choix : une fonction `appliquer(etat, evenement)` qui prend l'état courant et un événement (`CompteCree`, `ArgentDepose`, `ArgentRetire`) et retourne le nouvel état ; une fonction `reconstruire(evenements)` qui part d'un état vide et applique tous les événements dans l'ordre ; et une fonction `retirer(evenements, montant)` qui vérifie, à partir de l'état reconstruit, si le retrait est possible avant d'ajouter un nouvel événement au flux. Teste que l'état reconstruit après N événements correspond toujours à ce qu'on attend intuitivement.

## Ma synthèse


---
- [ ] 💛 Favori
