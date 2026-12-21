# Les discriminated unions en TypeScript

> Lundi 21 décembre 2026 · Langage & écosystème · Semaine 52

## En 5 lignes
Une discriminated union (union discriminée) en TypeScript est un type union composé de plusieurs formes d'objets différentes, qui partagent toutes un champ commun — souvent appelé `kind` ou `type` — dont la valeur littérale diffère pour chaque membre de l'union. Ce champ sert de « discriminant » : dès qu'un `switch` ou un `if` teste sa valeur, le compilateur TypeScript comprend automatiquement, dans chaque branche, à quel type précis de l'union il a affaire, et autorise l'accès aux champs propres à ce type sans cast ni vérification manuelle supplémentaire. Ce mécanisme reproduit, dans un langage à typage structurel comme TypeScript, un comportement proche du pattern matching exhaustif que l'on trouve dans des langages comme Rust (déjà traité dans ce carnet avec les traits) ou dans les sealed classes de Java : si l'on oublie de traiter un cas, l'option `strictNullChecks` combinée à une vérification d'exhaustivité (souvent via une fonction utilitaire `assertNever`) permet de faire échouer la compilation.

## Pourquoi c'est utile
Sans discriminant commun, représenter plusieurs variantes d'une même notion (par exemple différents types d'événements, de réponses d'API, ou d'états d'un composant d'interface) oblige souvent à des vérifications manuelles fragiles (`"champA" in objet`) ou à des casts de type non sûrs ; avec une discriminated union bien conçue, le compilateur garantit lui-même, à chaque modification du code, qu'aucun des cas possibles n'a été oublié dans la logique qui les traite.

## Ressources
- 🎬 [Deconstructing TypeScript's Type System](https://www.infoq.com/presentations/typescript-type-system) — Spencer Schneidenbach, NDC 2018, InfoQ (EN), ~59 min
- 📰 [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) — TypeScript Handbook, documentation officielle (EN), ~18 min de lecture
- 🔗 [React TypeScript Cheatsheet](https://github.com/typescript-cheatsheets/react) — typescript-cheatsheets (EN), ~12 min de lecture

## Exemple ou mini-exercice
Une discriminated union pour représenter l'état d'une requête réseau :
```typescript
type EtatRequete =
  | { kind: "chargement" }
  | { kind: "succes"; donnees: string[] }
  | { kind: "erreur"; message: string };

function afficher(etat: EtatRequete): string {
  switch (etat.kind) {
    case "chargement":
      return "Chargement en cours...";
    case "succes":
      return `Données reçues : ${etat.donnees.join(", ")}`; // etat.donnees accessible sans cast
    case "erreur":
      return `Erreur : ${etat.message}`; // etat.message accessible sans cast
  }
}
```
Essaie d'ajouter un quatrième cas à l'union, par exemple `{ kind: "annule" }`, sans mettre à jour la fonction `afficher` : si le mode `strict` est activé et qu'une vérification d'exhaustivité est en place sur le `switch`, TypeScript refusera de compiler tant que le nouveau cas n'est pas traité.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
