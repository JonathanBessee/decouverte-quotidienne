# Le pattern Circuit Breaker

> Samedi 24 octobre 2026 · Architecture logicielle · Semaine 43

## En 5 lignes
Le Circuit Breaker (disjoncteur) est un pattern de résilience inspiré des disjoncteurs électriques : il empêche un service de continuer à appeler un autre service déjà défaillant, évitant d'aggraver la situation en multipliant les appels voués à échouer. Le circuit a trois états : fermé (état normal, les appels passent et les échecs sont comptés) ; ouvert (après un trop grand nombre d'échecs consécutifs, le circuit « s'ouvre » et tous les appels échouent immédiatement sans même tenter d'atteindre le service en panne — un fail fast qui évite les timeouts longs et la saturation en cascade) ; et semi-ouvert (après un délai, le circuit laisse passer quelques appels de test pour vérifier si le service est redevenu disponible, avant de refermer complètement le circuit ou de rouvrir s'il échoue encore).

## Pourquoi c'est utile
Dès que ton système appelle un service externe ou un autre microservice qui peut tomber en panne, le Circuit Breaker évite l'effet domino classique où des centaines de requêtes en attente de timeout sur un service mort finissent par épuiser les ressources (threads, connexions) de l'appelant lui-même, propageant la panne à des parties du système qui, sans ce pattern, auraient pu continuer à fonctionner normalement.

## Ressources
- 🎬 [Protect your users with Circuit Breakers](https://pyvideo.org/europython-2016/protect-your-users-with-circuit-breakers.html) — Scott Triglia, EuroPython 2016 (EN), ~27 min
- 📰 [CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html) — Martin Fowler (EN), ~5 min de lecture
- 🔗 [Guide to Resilience4j](https://www.baeldung.com/guide-to-resilience4j) — Baeldung (EN), ~10 min de lecture, implémentation concrète en Java avec les trois états du circuit

## Exemple ou mini-exercice
Imagine un service `CatalogueProduits` qui appelle une API externe de prix souvent instable. Sans Circuit Breaker, chaque appel attend le timeout complet (ex. 30 secondes) avant d'échouer, bloquant des threads pendant tout ce temps si l'API est en panne. Avec un Circuit Breaker (ex. via Resilience4j) :
```java
CircuitBreakerConfig config = CircuitBreakerConfig.custom()
    .failureRateThreshold(50)          // ouvre le circuit si 50% des appels échouent
    .waitDurationInOpenState(Duration.ofSeconds(10))  // attend 10s avant de retester
    .slidingWindowSize(10)             // sur les 10 derniers appels
    .build();
```
Teste ce comportement en simulant artificiellement des échecs répétés de l'API de prix, et observe le circuit passer de fermé à ouvert (échecs immédiats, sans attendre le timeout) puis à semi-ouvert après le délai configuré.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
