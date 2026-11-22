# Approfondissement : Le pattern API Gateway

> Dimanche 22 novembre 2026 · Approfondissement · Semaine 47
> Fiche source : [6-samedi-architecture-api-gateway.md](6-samedi-architecture-api-gateway.md)

## Pourquoi ce sujet cette semaine
Aucune case ⭐ n'a été cochée sur les six fiches de code de la semaine 47 (Composition API Vue.js, fd, chezmoi, modèle de domaine anémique, pattern Facade, API Gateway). J'ai donc sélectionné moi-même le sujet le plus riche à creuser. Le pattern API Gateway se distingue par la richesse de son retour d'expérience en production à très grande échelle — avec des entreprises comme Netflix et Uber ayant documenté publiquement l'évolution, parfois douloureuse, de leur propre gateway — et par un ouvrage de référence qui le replace dans l'ensemble cohérent des patterns microservices.

## Rappel express
- L'API Gateway introduit un point d'entrée unique entre les clients et l'ensemble des microservices internes, centralisant routage, authentification et limitation de débit.
- Il évite d'exposer la complexité interne du système aux clients, qui n'ont plus besoin de connaître ni d'appeler directement chaque microservice.
- Des outils comme Kong, AWS API Gateway ou Spring Cloud Gateway implémentent concrètement ce pattern en production.

## Plan d'exploration
1. **Resituer dans le cadre théorique plus large** : lire le chapitre 8 de *Microservices Patterns* de Chris Richardson, consacré aux « External API patterns », qui replace l'API Gateway aux côtés du pattern Backend for Frontend dans une vue d'ensemble cohérente des patterns d'exposition d'API.
2. **Comprendre les défis à très grande échelle** : regarder la conférence de Mikey Cohen (Netflix) sur l'architecture edge de Netflix et son usage de Zuul, pour comprendre les problèmes concrets qui apparaissent quand un gateway doit absorber des milliards de requêtes par jour depuis plus de mille types d'appareils différents.
3. **Confronter la théorie à une migration réelle douloureuse** : lire l'article d'ingénierie d'Uber sur l'évolution de leur API Gateway, qui détaille la migration de plus de 1500 API depuis un système Node.js historique vers Go, à 500 000 requêtes par seconde — et les limites rencontrées, notamment une logique métier qui avait fini par s'accumuler excessivement dans le gateway lui-même.

## Pour aller vraiment loin
- 📖 Chris Richardson, *Microservices Patterns* (Manning, 2018, 520 p.) — chapitre 8, « External API patterns », consacré à l'API Gateway et au Backend for Frontend.
- 🎬 [Netflix's Edge Gateway Using Zuul](https://www.infoq.com/) — Mikey Cohen, SpringOne Platform 2016 (EN), ~57 min
- 📰 [The Architecture of Uber's API Gateway](https://www.uber.com/blog/) — Uber Engineering Blog, mai 2021 (EN), ~15 min de lecture

## Sujets voisins
1. GraphQL comme alternative à l'agrégation côté gateway, qui laisse le client décider précisément des données qu'il souhaite recevoir plutôt que de dépendre de réponses pré-agrégées côté serveur.
2. Le Service Mesh (Istio, Linkerd) comme complément à l'API Gateway : le gateway gère le trafic entrant externe (« north-south »), tandis que le service mesh gère le trafic entre microservices internes (« east-west »).
3. Le pattern Circuit Breaker, popularisé par la bibliothèque Hystrix de Netflix, souvent implémenté directement au niveau du gateway pour éviter qu'une panne d'un microservice ne se propage à l'ensemble du système.

## Mini-projet
Étends la configuration Spring Cloud Gateway de la fiche source en ajoutant une règle de rate limiting : limite chaque client à 10 requêtes par minute sur la route `/api/commandes/**`, en utilisant le filtre `RequestRateLimiter` fourni par Spring Cloud Gateway avec une implémentation Redis. Teste ensuite ce comportement en envoyant volontairement plus de requêtes que la limite autorisée en quelques secondes, et vérifie que le gateway renvoie bien une erreur 429 (Too Many Requests) sans que le microservice `commandes-service` n'ait jamais eu besoin d'implémenter cette logique lui-même.

## Ma synthèse


---
- [ ] 💛 Favori
