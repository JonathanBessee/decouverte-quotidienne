# Le pattern Observer

> Vendredi 25 septembre 2026 · Design Patterns · Semaine 39

## En 5 lignes
Le pattern Observer définit une relation un-à-plusieurs entre un « sujet » (l'objet observé) et une liste d'« observateurs » qui souhaitent être notifiés dès que le sujet change d'état, sans que le sujet ait besoin de connaître le détail de ce que chaque observateur fait de cette information. Le sujet expose simplement une méthode pour s'abonner (`subscribe`) et une pour se désabonner (`unsubscribe`) ; à chaque changement d'état, il parcourt sa liste d'observateurs et appelle leur méthode de notification. Concrètement, c'est exactement le mécanisme derrière un abonnement YouTube (chaque abonné est notifié à la sortie d'une nouvelle vidéo, sans que la chaîne ait besoin de connaître chaque abonné individuellement) ou derrière un écouteur d'événement dans une interface graphique (`onClick`, `onChange`). C'est aussi la base théorique de la programmation réactive moderne : RxJS, les Observables Angular, ou les hooks `useEffect` de React s'appuient tous, à des degrés divers, sur cette même idée de sujet observable et d'abonnés notifiés automatiquement.

## Pourquoi c'est utile
Sans ce pattern, chaque partie du code qui a besoin d'être informée d'un changement devrait interroger activement l'état à intervalles réguliers (polling) ou être codée en dur dans l'objet observé ; l'Observer découple complètement les deux, permettant d'ajouter de nouveaux abonnés sans jamais modifier le code du sujet.

## Ressources
- 🎬 [Observer Design Pattern: Easy Guide for Beginners](https://www.youtube.com/watch?v=7B1DFe0VBxI) — YouTube (EN), ~10 min
- 📰 [Design pattern Observateur (observer)](https://design-patterns.fr/observateur) — design-patterns.fr (FR), ~8 min de lecture
- 🔗 [Observateur / Observer](https://refactoring.guru/fr/design-patterns/observer) — Refactoring Guru (FR), ~10 min de lecture

## Exemple ou mini-exercice
Repère dans ton code un endroit où un objet A vérifie périodiquement l'état d'un objet B pour réagir à ses changements (polling), ou bien où B connaît directement A pour l'appeler quand il change. Inverse la dépendance : donne à B une liste d'observateurs et une méthode `subscribe(observateur)`, fais que A s'y abonne, et que B notifie tous ses abonnés à chaque changement d'état au lieu d'être interrogé.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
