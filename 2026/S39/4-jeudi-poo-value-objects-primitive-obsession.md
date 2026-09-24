# Les Value Objects contre la primitive obsession

> Jeudi 24 septembre 2026 · Conception orientée objet · Semaine 39

## En 5 lignes
La « primitive obsession » est ce réflexe très répandu de représenter des concepts métier avec de simples types primitifs — une adresse email en `string`, un montant en `float`, une plage de dates en deux `Date` séparées — plutôt que de créer un type dédié. Le problème, c'est que rien n'empêche alors de passer une chaîne invalide comme email, de mélanger des euros et des dollars dans un même calcul, ou de dupliquer partout la même logique de validation. Un Value Object résout ça : c'est un petit objet immuable qui encapsule une valeur et ses règles (un `Email` qui refuse de se construire sans arobase, un `Montant` qui porte toujours sa devise), et qui se compare par sa valeur plutôt que par son identité — deux `Montant` de 10 € sont égaux, peu importe qu'ils soient deux instances différentes en mémoire. Une fois validé une seule fois à la construction, le Value Object est ensuite utilisable partout dans le code sans jamais avoir à revérifier sa validité.

## Pourquoi c'est utile
Centraliser la validation et le comportement d'un concept métier dans un seul petit objet évite les bugs classiques de primitive obsession (comparer des unités différentes, oublier une validation dans un des dix endroits où l'email est utilisé) et rend le code auto-documenté : une signature `deplacer(montant: Montant)` en dit plus qu'un vague `deplacer(valeur: float)`.

## Ressources
- 🎬 [How to Use Value Objects to Solve Primitive Obsession](https://www.youtube.com/watch?v=P5CRea21R2E) — YouTube (EN), ~10 min
- 📰 [Primitive obsession](https://reefact.net/craftsmanship/code-smell/primitive-obsession/) — Reefact (FR), ~8 min de lecture
- 🔗 [Rails et les values objects](https://ouidou.fr/2022/11/25/rails-et-les-values-objects/) — Ouidou (FR), ~10 min

## Exemple ou mini-exercice
Repère dans ton code une donnée métier représentée par un type primitif nu (un email en `string`, un prix en `float`, un pourcentage en `int`). Crée une petite classe immuable qui l'encapsule, valide sa cohérence dans son constructeur (refuse de construire un email sans arobase, un pourcentage hors de 0-100), puis remplace toutes les utilisations du primitif par ce nouveau type.

## Mes 3 points retenus
1. Il y a un très fort lien entre Domain Driven Design et Value Object. 
2. Les Value Object doivent être immuable (l'état ne peut être modifié après sa création).
3. On peut, au sein de la classe, ajouter des comparateurs de comportement, des moyens de conversions (classe Monnaie: total, devise), etc...

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [x] 💛 Favori
