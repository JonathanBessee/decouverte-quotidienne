# Le pattern Bulkhead

> Samedi 5 décembre 2026 · Architecture logicielle · Semaine 49

## En 5 lignes
Le pattern Bulkhead (cloison étanche) tire son nom direct des navires, dont la coque est divisée en compartiments séparés par des cloisons étanches : si l'un d'eux se perce et prend l'eau, les cloisons empêchent l'inondation de se propager aux autres compartiments et de faire sombrer tout le navire. Appliqué à un système logiciel, ce pattern consiste à isoler les ressources (pools de connexions, threads, files d'attente) allouées à différents services, clients ou fonctionnalités, plutôt que de les faire toutes puiser dans une même réserve partagée. Ainsi, si un service dépendant devient lent ou saturé et épuise sa part de ressources, les autres services continuent de fonctionner normalement avec les ressources qui leur sont propres, au lieu que toute l'application s'effondre faute de threads ou de connexions disponibles. Ce pattern est souvent cité en lien avec la bibliothèque Netflix Hystrix (aujourd'hui en mode maintenance, remplacée notamment par Resilience4j), qui a popularisé son usage dans les architectures de microservices.

## Pourquoi c'est utile
Sans cette isolation, un seul service externe lent ou défaillant (une API tierce qui répond mal, une base de données saturée) peut épuiser tout le pool de threads partagé de ton application et rendre indisponibles des fonctionnalités qui n'ont, en elles-mêmes, strictement rien à voir avec ce service défaillant ; le Bulkhead garantit qu'une panne reste cantonnée au compartiment qui l'a causée.

## Ressources
- 🎬 [Resilience Engineering in a Microservice Landscape](https://gotopia.tech/sessions/149/resilience-engineering-in-a-microservice-landscape) — Maurice Zeijen, GOTO Amsterdam 2017 (EN), ~45 min
- 📰 [Bulkhead pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead) — Microsoft Azure Architecture Center (EN), ~9 min de lecture
- 🔗 [spring-boot-resilience4j-bulkhead](https://github.com/BootcampToProd/spring-boot-resilience4j-bulkhead) — BootcampToProd, dépôt d'exemple Spring Boot + Resilience4j (EN), ~18 min de lecture

## Exemple ou mini-exercice
Compare deux configurations d'un pool de threads avec Resilience4j :
```java
// Sans Bulkhead : un seul pool partagé par tous les appels externes
// Un service lent (ex. "service-facturation") peut épuiser tous les threads
// disponibles et bloquer aussi "service-notifications" et "service-profil"

// Avec Bulkhead : un pool dédié par service dépendant
BulkheadConfig configFacturation = BulkheadConfig.custom()
    .maxConcurrentCalls(10)
    .build();
Bulkhead bulkheadFacturation = Bulkhead.of("service-facturation", configFacturation);

BulkheadConfig configNotifications = BulkheadConfig.custom()
    .maxConcurrentCalls(10)
    .build();
Bulkhead bulkheadNotifications = Bulkhead.of("service-notifications", configNotifications);

// Si "service-facturation" sature ses 10 appels concurrents autorisés,
// "service-notifications" continue de fonctionner normalement avec son propre quota.
```
Essaie d'imaginer ce qui se passerait, dans ton propre système, si l'un de ses appels externes se mettait soudain à répondre très lentement : quelles autres fonctionnalités en pâtiraient si elles partagent le même pool de ressources ?

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
