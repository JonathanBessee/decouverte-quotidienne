# Le pattern API Gateway

> Samedi 21 novembre 2026 · Architecture logicielle · Semaine 47

## En 5 lignes
Dans une architecture microservices, le pattern API Gateway introduit un point d'entrée unique entre les clients (applications web, mobiles) et l'ensemble des microservices internes du système. Plutôt que de forcer chaque client à connaître et appeler directement les dizaines de microservices d'un système — et à gérer lui-même l'authentification, la limitation de débit, ou l'agrégation de plusieurs appels en une seule réponse —, l'API Gateway centralise ces préoccupations transverses en un seul endroit : il route chaque requête entrante vers le microservice approprié, vérifie l'authentification une seule fois, applique les règles de rate limiting, et peut même agréger plusieurs appels internes en une réponse unique pour simplifier le travail du client. Des outils comme Kong, AWS API Gateway ou Spring Cloud Gateway implémentent concrètement ce pattern en production.

## Pourquoi c'est utile
Dès que tes clients (applications mobiles, front-end web) doivent appeler directement une dizaine de microservices différents pour composer un seul écran, l'API Gateway t'évite d'exposer cette complexité interne au monde extérieur : les clients n'appellent plus qu'un seul point d'entrée stable, même si tu réorganises, fusionnes ou déplaces des microservices en coulisses — un changement d'architecture interne devient alors totalement invisible pour les clients déjà déployés.

## Ressources
- 🎬 [What is an API Gateway?](https://www.youtube.com/watch?v=hWRRdICvMNs) — IBM Technology (EN), ~10 min
- 📰 [Pattern: API Gateway](https://microservices.io/patterns/apigateway) — microservices.io, Chris Richardson (EN), ~10 min de lecture
- 🔗 [Backend-for-Frontend: the demo](https://dev.to/apisix/backend-for-frontend-the-demo-2240) — Nicolas Fränkel, avec le [dépôt de code associé](https://github.com/ajavageek/backend-for-frontend) (EN), ~15 min — distingue l'API Gateway généraliste du pattern Backend for Frontend, dédié à un client précis

## Exemple ou mini-exercice
Illustre le principe avec une configuration de routage minimaliste type Spring Cloud Gateway :
```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: service-utilisateurs
          uri: http://utilisateurs-service:8081
          predicates:
            - Path=/api/utilisateurs/**
        - id: service-commandes
          uri: http://commandes-service:8082
          predicates:
            - Path=/api/commandes/**
```
Le client n'appelle qu'un seul domaine (`api.monapp.com`), et le gateway route automatiquement vers le bon microservice selon le chemin demandé. Réfléchis à ce qu'il faudrait ajouter à cette configuration pour que le gateway rejette automatiquement toute requête dépassant 100 appels par minute pour un même client (rate limiting) — sans que chaque microservice n'ait besoin d'implémenter cette règle lui-même.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
