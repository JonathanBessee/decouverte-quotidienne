# Le pattern Strategy

> Vendredi 18 septembre 2026 · Design Patterns · Semaine 38

## En 5 lignes
Le pattern Strategy prend directement la suite de la composition vue jeudi : au lieu d'écrire un `if/else` (ou un `switch`) géant pour choisir entre plusieurs variantes d'un même comportement — plusieurs façons de calculer une remise, de trier une liste ou de valider un formulaire —, on extrait chaque variante dans sa propre classe (ou fonction) qui respecte une interface commune. Un objet « contexte » garde simplement une référence vers la stratégie active et lui délègue le travail, sans jamais savoir laquelle exactement il utilise. Changer de comportement à l'exécution revient alors à remplacer cette référence par une autre stratégie, sans toucher au contexte ni aux autres stratégies. C'est l'un des patterns comportementaux du Gang of Four (1994), et un exemple canonique du principe ouvert/fermé : le code est ouvert à l'extension (ajouter une stratégie) mais fermé à la modification (le contexte ne change pas).

## Pourquoi c'est utile
Dès qu'un `if/else` ou un `switch` sur un type ou un mode grossit à chaque nouvelle fonctionnalité, c'est souvent le signe qu'une famille de stratégies interchangeables essaie de sortir de ce bloc conditionnel.

## Ressources
- 🎬 [Le design pattern STRATEGY expliqué et appliqué en C#](https://www.youtube.com/watch?v=Y1K-OEW0p8U) — YouTube (FR), ~15 min
- 📰 [Stratégie / Strategy](https://refactoring.guru/fr/design-patterns/strategy) — Refactoring Guru (FR), ~10 min de lecture
- 🔗 [Le design pattern Strategy](https://artisandeveloppeur.fr/strategy-pattern/) — Artisan Développeur (FR), exemple de code, ~8 min

## Exemple ou mini-exercice
Repère dans ton code un `if/else` (ou `switch`) qui choisit entre plusieurs façons de faire la même chose (calculer un prix, formater une sortie, appliquer une règle métier). Extrais chaque branche dans sa propre classe/fonction respectant une même signature, puis fais en sorte que le code appelant reçoive la bonne stratégie sans avoir à connaître la logique de sélection.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
