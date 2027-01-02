# Le pattern Idempotency Key

> Samedi 2 janvier 2027 · Architecture logicielle · Semaine 53

## Pourquoi c'est utile

Dans un système distribué, un client peut renvoyer une requête sans savoir si la première a réellement échoué ou si seule la réponse s'est perdue (timeout réseau, coupure). Si cette requête déclenche un paiement ou une création de ressource, la rejouer telle quelle peut produire un doublon — facturer deux fois le même client, par exemple. Le pattern Idempotency Key résout ce problème : le client génère une clé unique (souvent un UUID) pour chaque opération logique et l'attache à la requête. Le serveur mémorise la réponse associée à cette clé pendant une durée donnée ; si la même clé revient, il renvoie la réponse déjà calculée au lieu de ré-exécuter l'opération. Ce mécanisme rend les retries sûrs, ce qui est essentiel pour construire des API fiables à l'échelle d'une architecture distribuée.

## Exemple ou mini-exercice

Imagine une API `POST /paiements` : le client génère une clé `Idempotency-Key: 7f3e...` et l'envoie en en-tête HTTP. Côté serveur, avant de traiter la requête, on vérifie si cette clé existe déjà dans un cache ou une table dédiée. Si oui, et que les paramètres de la requête correspondent, on renvoie directement la réponse stockée (même code HTTP, même corps) sans retraiter le paiement. Si les paramètres diffèrent pour une clé déjà vue, on renvoie une erreur (ex. HTTP 409 Conflict), car cela signale une mauvaise utilisation de la clé. Exercice : esquisse le schéma d'une table `idempotency_keys` (clé, hash des paramètres, réponse sérialisée, statut, expiration) qui permettrait d'implémenter ce mécanisme pour une API de paiement.

## Ressources

- 🎬 [Arpit Bhayani — « Designing Idempotent API Endpoints for Payments at Stripe »](https://arpitbhayani.me/videos/designing-idempotent-api-endpoints-for-payments-at-stripe)
- 📰 [Stripe — Documentation officielle « Idempotent requests »](https://docs.stripe.com/idempotency)
- 🔗 [AWS Builders' Library — « Making retries safe with idempotent APIs »](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-apis/) (Malcolm Featonby)

## Question pour aller plus loin

Une clé d'idempotence doit-elle être générée et fournie par le client (comme chez Stripe) ou peut-elle être dérivée automatiquement côté serveur à partir du contenu de la requête — et quels compromis cela implique-t-il en termes de sécurité et de fiabilité ?

## Mes 3 points retenus

-
-
-

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
