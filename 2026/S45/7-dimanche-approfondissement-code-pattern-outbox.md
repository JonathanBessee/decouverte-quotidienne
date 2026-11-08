# Approfondissement : Le pattern Outbox (Transactional Outbox)

> Dimanche 8 novembre 2026 · Approfondissement · Semaine 45
> Fiche source : [6-samedi-architecture-outbox.md](6-samedi-architecture-outbox.md)

## Pourquoi ce sujet cette semaine
Aucune case ⭐ n'a été cochée sur les six fiches de code de la semaine 45 (pointeurs de fonctions en C, zoxide, lazygit, DIP, pattern State, pattern Outbox). J'ai donc sélectionné moi-même le sujet le plus riche à creuser. Le pattern Outbox se distingue des cinq autres sujets de la semaine par son ancrage direct dans un problème fondamental des systèmes distribués — la cohérence entre plusieurs sources de vérité — traité en profondeur dans un ouvrage de référence de l'ingénierie logicielle et illustré par des retours d'expérience réels d'entreprises l'ayant mis en production à grande échelle.

## Rappel express
- Le pattern Outbox résout le problème de cohérence entre une écriture en base de données et la publication d'un événement associé, en les rendant atomiques via une seule transaction locale.
- L'événement est écrit dans une table « outbox » dédiée au sein de la même transaction que l'écriture métier, puis un processus séparé (relai ou Change Data Capture comme Debezium) le publie réellement vers le bus de messages.
- Cette approche évite le recours à une transaction distribuée coûteuse, tout en garantissant qu'aucun événement n'est jamais perdu ni publié de façon incohérente avec l'état réel de la base.

## Plan d'exploration
1. **Resituer dans le cadre théorique plus large** : lire le chapitre « Keeping Systems in Sync » de *Designing Data-Intensive Applications* de Martin Kleppmann, qui traite du Change Data Capture et de la synchronisation entre systèmes bien au-delà du seul cas du pattern Outbox.
2. **Comprendre les patterns avancés de CDC** : regarder la conférence de Gunnar Morling (créateur de Debezium) « Advanced Change Data Streaming Patterns in Distributed Systems », qui replace le pattern Outbox aux côtés d'autres techniques comme le Strangler Fig et le Saga (déjà vus dans de précédentes fiches) dans une vue d'ensemble cohérente.
3. **Confronter la théorie à une mise en production réelle** : lire le retour d'expérience de Zapier, « Lessons From Using the Outbox Pattern at Scale », qui détaille les arbitrages concrets (SQLite local, mode WAL, puis architecture sidecar S3/SQS) faits pour tenir la charge en production.

## Pour aller vraiment loin
- 📖 Martin Kleppmann, *Designing Data-Intensive Applications* (O'Reilly, 2017) — l'ouvrage de référence sur la conception des systèmes de données à grande échelle, avec un chapitre entier sur la synchronisation de systèmes et le Change Data Capture.
- 🎬 [Advanced Change Data Streaming Patterns in Distributed Systems](https://www.youtube.com/watch?v=JsihpvQEv2c) — Gunnar Morling & Hans-Peter Grahsl, conférence Flink Forward / Kafka Summit (EN), ~40 min
- 📰 [Lessons From Using the Outbox Pattern at Scale](https://zapier.com/blog) — Sugat Mahanti, retour d'expérience Zapier (EN), ~12 min de lecture — complété par [Designing Clear Street's First Transactional Outbox Pattern](https://www.clearstreet.io/insights) — Clear Street (EN), ~10 min de lecture

## Sujets voisins
1. Le Change Data Capture au sens large, au-delà du seul pattern Outbox : comment synchroniser en continu plusieurs systèmes à partir du journal de transactions d'une base de données.
2. Le théorème CAP et les compromis entre cohérence et disponibilité dans les systèmes distribués, qui expliquent pourquoi des patterns comme l'Outbox sont nécessaires plutôt que des transactions distribuées classiques.
3. Le pattern Saga pour coordonner des transactions métier qui s'étendent sur plusieurs services, souvent construit en complément du pattern Outbox pour garantir la fiabilité de chaque étape.

## Mini-projet
Implémente un relai outbox minimaliste en pseudo-code (ou dans le langage de ton choix) : une table `outbox` avec les colonnes `id`, `type_evenement`, `payload`, `publie`, `cree_le`. Écris une boucle qui, toutes les 5 secondes, sélectionne les 10 lignes non publiées les plus anciennes, simule leur envoi vers un bus de messages (un simple `print`), puis marque chaque ligne comme publiée. Ajoute ensuite une gestion d'erreur : si l'envoi d'une ligne échoue, elle doit rester marquée comme non publiée pour être retentée au prochain passage — et réfléchis à ce qui garantit qu'un même événement ne sera jamais publié deux fois à l'insu du consommateur final.

## Ma synthèse


---
- [ ] 💛 Favori
