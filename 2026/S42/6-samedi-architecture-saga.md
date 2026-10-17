# Le pattern Saga

> Samedi 17 octobre 2026 · Architecture logicielle · Semaine 42

## En 5 lignes
Dans une architecture microservices, une opération métier unique (ex. « passer une commande ») touche souvent plusieurs services distincts (paiement, inventaire, livraison), chacun avec sa propre base de données — impossible d'utiliser une transaction ACID classique qui engloberait tout. Le pattern Saga résout ce problème en décomposant l'opération en une séquence d'étapes locales indépendantes, chacune avec sa propre transaction locale, et en associant à chaque étape une transaction de compensation capable d'en annuler l'effet si une étape ultérieure échoue. Si le paiement réussit mais que la réservation de stock échoue, la Saga déclenche la compensation correspondante (remboursement) plutôt qu'un rollback global impossible à réaliser. On distingue deux styles de coordination : la Saga orchestrée (un coordinateur central dirige explicitement chaque étape) et la Saga chorégraphiée (chaque service réagit aux événements des autres sans coordinateur central, via un bus de messages).

## Pourquoi c'est utile
Dès que ton système est découpé en plusieurs services avec des bases de données séparées et qu'une opération métier doit malgré tout rester cohérente de bout en bout, le pattern Saga permet d'obtenir cette cohérence de façon maîtrisée, sans sacrifier l'indépendance de chaque service ni réintroduire une transaction distribuée globale fragile.

## Ressources
- 🎬 [Data Consistency in Microservices Using Sagas](https://www.infoq.com/presentations/saga-microservices) — Chris Richardson, QCon SF 2017, InfoQ (EN, inscription gratuite requise), ~52 min
- 📰 [Pattern: Saga](https://microservices.io/patterns/data/saga.html) — microservices.io, Chris Richardson (EN), ~10 min de lecture
- 🔗 [Saga distributed transactions pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga) — Azure Architecture Center (EN), ~8 min de lecture — détaille aussi la distinction orchestration vs chorégraphie

## Exemple ou mini-exercice
Imagine une Saga « Passer une commande » avec trois étapes : `ReserverStock`, `EncaisserPaiement`, `ExpedierColis`. Pour chaque étape, définis sa compensation :
```
ReserverStock          ↔  LibererStock
EncaisserPaiement      ↔  RembourserPaiement
ExpedierColis          ↔  (pas de compensation possible une fois expédié — dernière étape à sécuriser en priorité)
```
Écris un petit coordinateur (Saga orchestrée) qui exécute ces étapes dans l'ordre, et qui, si `EncaisserPaiement` échoue après que `ReserverStock` a réussi, appelle automatiquement `LibererStock` pour annuler l'effet de la première étape.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
