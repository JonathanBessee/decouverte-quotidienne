# Le pattern Strangler Fig

> Samedi 3 octobre 2026 · Architecture logicielle · Semaine 40

## En 5 lignes
Le Strangler Fig (« figuier étrangleur ») est un pattern de migration incrémentale popularisé par Martin Fowler, nommé par analogie avec une liane tropicale qui pousse autour d'un arbre hôte, finit par l'envelopper entièrement et le remplace progressivement sans jamais créer de « trou » dans le feuillage. Appliqué à un système legacy, l'idée est d'intercepter les appels entrants (via une façade, un reverse proxy ou une passerelle API) et de rediriger progressivement, fonctionnalité par fonctionnalité, vers un nouveau service qui remplace l'ancien — tout en laissant l'ancien système gérer ce qui n'a pas encore été migré. Une fois que toutes les fonctionnalités ont été « étranglées » et redirigées vers le nouveau système, l'ancien peut être mis hors service sans jamais avoir eu besoin d'une interruption totale ni d'une réécriture complète en une seule fois.

## Pourquoi c'est utile
C'est l'alternative la plus sûre à la réécriture complète (« big bang rewrite ») d'un monolithe legacy critique : chaque migration est petite, testable et réversible isolément, ce qui réduit considérablement le risque par rapport à un remplacement intégral d'un coup.

## Ressources
- 🎬 [Application modernization, microservices & the strangler fig pattern](https://www.youtube.com/watch?v=ml1Yb-ddGt0) — AWS re:Invent 2023 (EN), ~60 min
- 📰 [StranglerFigApplication](https://martinfowler.com/bliki/StranglerFigApplication.html) — Martin Fowler (EN), ~6 min de lecture
- 🔗 [Strangler Fig pattern](https://learn.microsoft.com/en-gb/azure/architecture/patterns/strangler-fig) — Azure Architecture Center (EN), ~10 min

## Exemple ou mini-exercice
Imagine une API legacy monolithique exposée sur `/api/*`. Place un reverse proxy (ou une API Gateway) devant elle, qui route par défaut tout le trafic vers l'ancien système. Choisis une seule route à faible risque (ex. `GET /api/produits/:id`), réimplémente-la dans un nouveau service, puis change uniquement la règle de routage de cette route précise pour qu'elle pointe vers le nouveau service — sans toucher au reste. Répète route par route jusqu'à ce que l'ancien système ne reçoive plus aucun trafic.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [x] ⭐ Approfondir ce sujet dimanche
- [x] 💛 Favori
