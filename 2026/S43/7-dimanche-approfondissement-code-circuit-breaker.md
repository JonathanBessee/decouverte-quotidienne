# Approfondissement — Le pattern Circuit Breaker

> Dimanche 25 octobre 2026 · Approfondissement (Code & ingénierie logicielle) · Semaine 43
> Fiche d'origine : [6-samedi-architecture-circuit-breaker.md](6-samedi-architecture-circuit-breaker.md)

Aucune fiche code n'a été cochée `⭐` cette semaine. Parmi les six sujets abordés (les context managers Python, jq, Zellij, l'Open/Closed Principle, le pattern Adapter, le Circuit Breaker), c'est le Circuit Breaker qui offre le plus de profondeur à creuser : c'est un pattern de résilience éprouvé à très grande échelle en production, avec un livre fondateur et des bibliothèques matures. C'est donc celui-ci qui est approfondi ici.

## Rappel express
Le Circuit Breaker empêche un service de continuer à appeler un autre service déjà défaillant, en ouvrant le circuit (fail fast) après un trop grand nombre d'échecs, avant de retester périodiquement en état semi-ouvert si le service est redevenu disponible.

## Plan d'exploration

### 1. Les trois états du circuit en pratique
Notions clés : le passage fermé → ouvert → semi-ouvert, les seuils qui déclenchent chaque transition, les risques de mal calibrer ces seuils (trop sensible = faux positifs, pas assez = ne protège pas à temps).
Ressource : [Protect your users with Circuit Breakers](https://pyvideo.org/europython-2016/protect-your-users-with-circuit-breakers.html) — Scott Triglia, EuroPython 2016 (EN).

### 2. Le principe théorique et son origine
Notions clés : l'analogie avec le disjoncteur électrique, pourquoi « fail fast » protège mieux le système global qu'un timeout long.
Ressource : [CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html) — Martin Fowler (EN).

### 3. L'implémentation pratique avec une bibliothèque mature
Notions clés : la configuration des seuils (taux d'échec, taille de fenêtre glissante, délai en état ouvert) dans une bibliothèque de production réelle.
Ressource : [Guide to Resilience4j](https://www.baeldung.com/guide-to-resilience4j) — Baeldung (EN).

## Pour aller vraiment loin
- 📖 *Release It! Design and Deploy Production-Ready Software*, Michael T. Nygard, Pragmatic Bookshelf, 2e éd. 2018 — le livre fondateur qui a popularisé le Circuit Breaker comme pattern de stabilité, aux côtés du Bulkhead et du Timeout.
- 🔗 Documentation complète de [Polly](https://www.pollydocs.org/) (.NET, `CircuitBreakerStrategyOptions`) ou du [wiki Resilience4j](https://github.com/resilience4j/resilience4j) — pour aller au-delà du guide d'introduction et explorer la configuration avancée en production.
- 📰 L'histoire de Hystrix, la bibliothèque de circuit breaker créée par Netflix en 2012 (annonce sur TechCrunch, « Netflix Releases Hystrix… ») — étude de cas d'un usage à très grande échelle ; Hystrix est aujourd'hui en mode maintenance, Netflix recommandant Resilience4j pour les nouveaux projets, ce qui illustre aussi l'évolution de l'écosystème.

## Sujets voisins
1. Le pattern Bulkhead, qui isole les ressources (threads, connexions) par type de requête pour qu'une panne localisée ne consomme pas toutes les ressources partagées.
2. Le pattern Retry avec backoff exponentiel, qui réessaie un appel échoué en espaçant progressivement les tentatives plutôt que de les répéter immédiatement.
3. Le Chaos Engineering (popularisé par le Chaos Monkey de Netflix), qui consiste à injecter délibérément des pannes en production pour vérifier que les mécanismes de résilience comme le Circuit Breaker fonctionnent réellement.

## Mini-projet
Reprends le mini-projet de la fiche d'origine (`CatalogueProduits` protégé par un Circuit Breaker Resilience4j) et ajoute un mécanisme de Retry avec backoff exponentiel en complément : avant que le circuit ne s'ouvre complètement, chaque appel échoué doit être retenté jusqu'à 3 fois, avec un délai qui double à chaque tentative (ex. 100ms, 200ms, 400ms). Observe comment Retry et Circuit Breaker se complètent : Retry absorbe les échecs ponctuels et transitoires, tandis que le Circuit Breaker protège contre une panne prolongée que les retries ne feraient qu'aggraver.

## Ma synthèse


---
- [ ] 💛 Favori
