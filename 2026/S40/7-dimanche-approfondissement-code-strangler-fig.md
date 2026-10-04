# Approfondissement — Le pattern Strangler Fig

> Dimanche 4 octobre 2026 · Approfondissement (Code & ingénierie logicielle) · Semaine 40
> Fiche d'origine : [6-samedi-architecture-strangler-fig.md](6-samedi-architecture-strangler-fig.md)

## Rappel express
Le Strangler Fig est un pattern de migration incrémentale d'un système legacy, nommé par analogie avec une liane tropicale qui enveloppe progressivement un arbre hôte jusqu'à le remplacer entièrement. En pratique : on intercepte les appels entrants (via une façade ou une API Gateway) et on redirige, fonctionnalité par fonctionnalité, vers un nouveau système — sans jamais devoir réécrire l'ancien système d'un seul coup.

## Plan d'exploration

### 1. Le principe et la métaphore
Notions clés : l'interception des appels entrants, le remplacement incrémental fonctionnalité par fonctionnalité, la réversibilité de chaque étape (contrairement à une réécriture complète).
Ressource : [StranglerFigApplication](https://martinfowler.com/bliki/StranglerFigApplication.html) — Martin Fowler (EN), ~6 min de lecture.

### 2. La mise en œuvre technique
Notions clés : le rôle d'une API Gateway ou d'un reverse proxy comme point d'interception, le routage progressif route par route, l'importance de tests de parité entre ancien et nouveau comportement avant de basculer le trafic.
Ressource : [Strangler Fig pattern](https://learn.microsoft.com/en-gb/azure/architecture/patterns/strangler-fig) — Azure Architecture Center (EN), ~10 min de lecture.

### 3. Le pattern appliqué à grande échelle
Notions clés : les retours d'expérience d'entreprises qui modernisent des systèmes critiques en production sans interruption de service, les compromis entre vitesse de migration et risque.
Ressource : [Application modernization, microservices & the strangler fig pattern](https://www.youtube.com/watch?v=ml1Yb-ddGt0) — AWS re:Invent 2023 (EN), ~60 min.

## Pour aller vraiment loin
- 📖 *Monolith to Microservices*, Sam Newman, O'Reilly, 2019 — contient un chapitre dédié aux patterns de migration incrémentale, dont le Strangler Fig en détail (livre, achat ou abonnement O'Reilly Learning).
- 🎓 « Microservices: Transition Strategies and Techniques » / « Your Microservices Transition », Rag Dhiman — cours Pluralsight traitant explicitement du strangler application pattern (abonnement Pluralsight).
- 🔗 [Using the Strangler Fig Pattern at Shopify](https://maintainable.fm/) (épisode avec Adrianna Chang, ingénieure Shopify) et l'article du blog d'ingénierie Shopify « Deconstructing the Monolith » (shopify.engineering) — étude de cas réelle de migration d'un monolithe Ruby on Rails de 2,8 millions de lignes via ce pattern, gratuit.

## Sujets voisins
1. Le pattern « Branch by Abstraction », une autre technique de migration incrémentale sans interruption.
2. La décomposition d'un monolithe guidée par le Domain-Driven Design (bounded contexts).
3. Le débat « modular monolith vs microservices » (le cas Shopify, ou le retour en arrière partiel d'Amazon Prime Video sur les microservices).

## Mini-projet
Prends une application existante (même un petit projet perso) avec au moins deux routes ou fonctionnalités distinctes. Place un reverse proxy léger (nginx, ou un simple routeur applicatif) devant elle. Extrais une seule fonctionnalité dans un nouveau module ou service séparé, puis change uniquement la règle de routage de cette fonctionnalité pour qu'elle pointe vers le nouveau module — en gardant tout le reste inchangé. Vérifie que le comportement observable (réponses, performances) est strictement identique avant et après.

## Ma synthèse


---
- [ ] 💛 Favori
