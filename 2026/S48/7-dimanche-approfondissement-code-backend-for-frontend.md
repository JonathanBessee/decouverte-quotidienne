# Approfondissement : Le pattern Backend for Frontend (BFF)

> Dimanche 29 novembre 2026 · Approfondissement · Semaine 48
> Fiche source : [6-samedi-architecture-backend-for-frontend.md](6-samedi-architecture-backend-for-frontend.md)

## Pourquoi ce sujet cette semaine
Aucune case ⭐ n'a été cochée sur les six fiches de code de la semaine 48 (pattern matching Python, HTTPie, Neovim/lazy.nvim, immutabilité des objets, pattern Proxy, Backend for Frontend). J'ai donc sélectionné moi-même le sujet le plus riche à creuser. Le pattern BFF se distingue par son ancrage dans un débat architectural toujours actif — son articulation avec GraphQL et les micro-frontends — et par l'existence d'un deuxième cas réel documenté, chez Netflix, qui illustre une approche différente de celle de SoundCloud déjà vue dans la fiche source.

## Rappel express
- Le BFF crée une couche backend dédiée par type de client (web, mobile iOS, mobile Android), chacune agrégeant les données de plusieurs microservices dans le format précis attendu par ce client.
- Ce pattern évite aux équipes frontend de devoir orchestrer elles-mêmes des appels multiples et une logique d'agrégation complexe côté client.
- Il se distingue de l'API Gateway généraliste, qui offre un seul point d'entrée partagé par tous les clients plutôt qu'une couche dédiée par client.

## Plan d'exploration
1. **Resituer dans le cadre théorique de référence** : lire le chapitre 14 de *Building Microservices* (2e édition) de Sam Newman, qui traite le BFF aux côtés d'alternatives comme le Central Aggregating Gateway, les Micro Frontends et GraphQL dans une vue d'ensemble cohérente des patterns d'interface utilisateur.
2. **Comprendre l'articulation avec GraphQL à grande échelle** : regarder la conférence de Jennifer Shin et Stephen Spalding (ingénieurs API chez Netflix) sur la fédération GraphQL, qui montre comment Netflix a fait évoluer son architecture d'API au-delà du simple BFF par type de client.
3. **Confronter deux approches réelles différentes** : comparer le cas SoundCloud (un BFF distinct et classique par type de client) à l'architecture « hourglass » de Netflix documentée par Daniel Jacobson, qui utilise un point d'entrée unique (Zuul) avec une logique d'adaptation par appareil plutôt que des BFF entièrement séparés.

## Pour aller vraiment loin
- 📖 Sam Newman, *Building Microservices* (2e édition, O'Reilly, 2021) — chapitre 14, « User Interfaces », qui traite le BFF dans son contexte architectural complet.
- 🎬 [How Netflix Scales its API with GraphQL Federation](https://www.infoq.com/presentations/netflix-api-graphql-federation/) — Jennifer Shin & Stephen Spalding, QCon Plus 2020 (EN)
- 📰 Daniel Jacobson, « Scaling the Netflix API » — présentations techniques publiques sur l'architecture « hourglass » de l'API Netflix, disponibles sur le wiki GitHub Netflix/Zuul (EN)

## Sujets voisins
1. GraphQL comme alternative ou complément au BFF pour l'agrégation de données : plutôt que de créer un BFF distinct par client, un serveur GraphQL unique laisse chaque client demander exactement les champs dont il a besoin.
2. Les micro-frontends, un pattern complémentaire côté frontend qui découpe l'interface utilisateur elle-même en modules indépendants, souvent associé au BFF pour aligner les découpages frontend et backend.
3. Le risque de duplication de logique métier entre plusieurs BFF maintenus séparément, et le coût organisationnel (loi de Conway, Team Topologies) de faire porter chaque BFF par une équipe différente plutôt que par une équipe transverse.

## Mini-projet
Étends le mini-exercice de la fiche source en ajoutant un troisième BFF (`BFF-Montre-connectee`) qui n'agrège qu'une seule donnée critique (le statut de la dernière commande) dans un format ultra-minimal adapté à un petit écran. Compare ensuite la quantité de logique d'agrégation dupliquée entre les trois BFF (`BFF-Mobile`, `BFF-Web`, `BFF-Montre-connectee`) qui appellent tous les mêmes microservices internes, et réfléchis à ce qu'il faudrait extraire dans une bibliothèque partagée entre ces trois BFF pour éviter de réécrire trois fois la même logique d'appel aux microservices.

## Ma synthèse


---
- [ ] 💛 Favori
