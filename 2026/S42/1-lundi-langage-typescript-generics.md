# Les types génériques (generics) en TypeScript

> Lundi 12 octobre 2026 · Langage & écosystème (TypeScript) · Semaine 42

## En 5 lignes
Les generics permettent d'écrire des fonctions, classes ou interfaces qui fonctionnent avec plusieurs types sans sacrifier la vérification de type. Au lieu d'écrire `function identite(valeur: any): any`, qui accepte et retourne n'importe quoi en perdant toute information de type, on écrit `function identite<T>(valeur: T): T` : `T` est un paramètre de type, déterminé au moment de l'appel de la fonction, et TypeScript garantit que ce qui entre et ce qui sort ont le même type concret. Appelée avec une chaîne (`identite("salut")`), la fonction retourne un `string` typé ; appelée avec un nombre, elle retourne un `number` typé — sans jamais avoir à écrire une version différente de la fonction pour chaque type.

## Pourquoi c'est utile
Dès que tu écris une fonction, une classe ou une structure de données générique (une liste, un cache, un wrapper de résultat d'API) qui doit fonctionner avec plusieurs types différents, les generics évitent le choix entre dupliquer le code pour chaque type ou utiliser `any` et perdre toute sécurité de typage — tu gardes la réutilisabilité ET la vérification de type à la compilation.

## Ressources
- 🎬 [Learn TypeScript Generics In 13 Minutes](https://www.youtube.com/watch?v=EcCTIExsqmI) — Web Dev Simplified (EN), ~13 min
- 📰 [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html) — TypeScript Handbook, documentation officielle (EN), ~10 min de lecture
- 🔗 [How To Use Generics in TypeScript](https://www.digitalocean.com/community/tutorials/how-to-use-generics-in-typescript) — DigitalOcean (EN), ~10 min de lecture

## Exemple ou mini-exercice
Remplace cette fonction qui perd toute information de type :
```typescript
function premierElement(tableau: any[]): any {
    return tableau[0];
}
```
par une version générique qui préserve le type exact du contenu du tableau :
```typescript
function premierElement<T>(tableau: T[]): T {
    return tableau[0];
}

const nombre = premierElement([1, 2, 3]); // typé number
const mot = premierElement(["a", "b"]); // typé string
```
Ajoute ensuite une contrainte pour n'accepter que des types possédant une propriété `id` :
```typescript
function trouverParId<T extends { id: number }>(items: T[], id: number): T | undefined {
    return items.find(item => item.id === id);
}
```

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
