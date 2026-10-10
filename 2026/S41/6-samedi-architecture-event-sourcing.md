# L'Event Sourcing

> Samedi 10 octobre 2026 · Architecture logicielle · Semaine 41

## En 5 lignes
L'Event Sourcing est un pattern d'architecture qui change radicalement la façon de stocker les données : au lieu de ne garder que l'état actuel d'une entité (« le compte a un solde de 150€ »), on enregistre la séquence complète et immuable des événements qui ont mené à cet état (`CompteCréé`, `ArgentDéposé(200€)`, `ArgentRetiré(50€)`). L'état actuel n'est jamais stocké directement : il se déduit en « rejouant » tous les événements dans l'ordre depuis le début. Ce changement de perspective — stocker le « pourquoi » et le « comment » plutôt que juste le « quoi » — fournit gratuitement un historique complet et un véritable audit trail de tout ce qui s'est passé, et permet de reconstruire l'état d'une entité à n'importe quel instant du passé. C'est un pattern souvent combiné avec CQRS : les événements alimentent le côté « commande » (écriture), tandis que des vues matérialisées, reconstruites à partir du flux d'événements, servent le côté « requête » (lecture).

## Pourquoi c'est utile
Dès que tu as besoin de savoir non seulement « quel est l'état actuel » mais aussi « comment en est-on arrivé là » (traçabilité réglementaire, debugging d'un état incohérent, rejouer un scénario pour le tester), l'Event Sourcing te donne cet historique complet par construction, plutôt que de devoir le reconstituer après coup à partir de logs épars.

## Ressources
- 🎬 [Event Sourcing Core Concepts](https://www.youtube.com/watch?v=HKspPiCGE2E) — CodeOpinion, Derek Comartin (EN), ~12 min
- 📰 [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) — Martin Fowler (EN), ~12 min de lecture
- 🔗 [Event Sourcing design pattern](https://learn.microsoft.com/en-us/samples/azure-samples/cosmos-db-design-patterns/event-sourcing/) — Microsoft Learn, exemple Azure Cosmos DB (EN), ~10 min de lecture — illustre aussi le couplage avec CQRS via un change feed

## Exemple ou mini-exercice
Plutôt que de modifier directement une ligne `solde` en base de données :
```
UPDATE comptes SET solde = solde - 50 WHERE id = 42;
```
enregistre un événement immuable dans un flux append-only :
```json
{ "type": "ArgentRetire", "compteId": 42, "montant": 50, "horodatage": "2026-10-10T14:00:00Z" }
```
Écris ensuite une fonction `reconstruireSolde(evenements)` qui parcourt la liste des événements d'un compte (`CompteCree`, `ArgentDepose`, `ArgentRetire`) et recalcule le solde actuel en les appliquant un par un dans l'ordre, pour vérifier que l'état reconstruit correspond bien à ce qu'on attend.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
