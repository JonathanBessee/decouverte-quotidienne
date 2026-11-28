# Le pattern Backend for Frontend (BFF)

> Samedi 28 novembre 2026 · Architecture logicielle · Semaine 48

## En 5 lignes
Le pattern Backend for Frontend consiste à créer une couche backend dédiée et spécifique pour chaque type de client — une application web, une application mobile iOS, une application mobile Android — plutôt que d'exposer une seule API générique à tous les clients indifféremment. Chaque BFF est conçu et optimisé précisément pour les besoins de son client : il agrège les données de plusieurs microservices internes exactement dans le format attendu par ce client précis, ce qui évite aux équipes frontend de devoir elles-mêmes gérer des appels multiples et une logique d'agrégation complexe côté client. Ce pattern, popularisé par SoundCloud et documenté notamment par Sam Newman, est souvent comparé à l'API Gateway généraliste : là où l'API Gateway offre un seul point d'entrée partagé par tous les clients, le BFF va plus loin en créant une couche backend entièrement dédiée par type de client, adaptée aux cas où les besoins entre ces types diffèrent fortement (un écran mobile n'a souvent besoin que d'une fraction des données qu'affiche l'équivalent desktop).

## Pourquoi c'est utile
Dès que tes différents clients (web, mobile iOS, mobile Android) ont des besoins en données suffisamment différents pour qu'une API généraliste unique devienne un compromis insatisfaisant pour tous — trop lourde pour le mobile, pas assez riche pour le web —, le pattern BFF te permet de donner à chaque équipe frontend exactement ce dont elle a besoin, sans jamais la forcer à sur-demander des données inutiles ni à orchestrer elle-même plusieurs appels à des microservices internes.

## Ressources
- 🎬 [Why BFF (Backend for Frontend) Is Key to Your Microservices Journey: A Morningstar Case Study](https://gotopia.tech/sessions/114/why-bff-backend-for-frontend-is-key-to-your-microservices-journey-a-morningstar-case-study) — Brian Grant & Krishnan Ramanathan, GOTO Chicago 2017 (EN), ~43 min
- 📰 [Pattern: Backends For Frontends](https://samnewman.io/patterns/architectural/bff/) — Sam Newman (EN), ~10 min de lecture
- 📰 [Service Architecture at SoundCloud — Part 1: Backends for Frontends](https://developers.soundcloud.com/blog/service-architecture-1) — SoundCloud Engineering Blog (EN), ~10 min de lecture

## Exemple ou mini-exercice
Illustre le principe avec deux BFF distincts pour un même ensemble de microservices :
```
Microservices internes : ServiceUtilisateurs, ServiceCommandes, ServiceRecommandations

BFF-Mobile (route /mobile/accueil) :
  → agrège : nom utilisateur + 3 dernières commandes (résumé) + 2 recommandations
  → réponse légère, optimisée pour une connexion mobile limitée

BFF-Web (route /web/accueil) :
  → agrège : profil complet + historique complet des commandes + 10 recommandations détaillées
  → réponse riche, adaptée à un écran large
```
Les deux BFF appellent les mêmes microservices internes, mais chacun agrège et formate la réponse différemment selon les besoins réels de son client. Réfléchis à ce qui se passerait si tu n'avais qu'une seule API généraliste pour les deux clients : quelles données le client mobile recevrait-il inutilement, et quelles données le client web devrait-il redemander séparément ?

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
