# Rendre les états illégaux impossibles à représenter

> Jeudi 24 décembre 2026 · Conception orientée objet · Semaine 52

## En 5 lignes
« Making illegal states unrepresentable » (rendre les états illégaux impossibles à représenter) est un principe de conception popularisé par Yaron Minsky chez Jane Street, et largement diffusé dans la communauté des langages fonctionnels (OCaml, F#, Elm, Haskell) avant de se répandre vers des langages plus mainstream comme TypeScript ou Java moderne. L'idée centrale consiste à concevoir ses types de données de telle sorte qu'il devienne structurellement impossible, au moment même de la compilation, de construire une valeur représentant un état incohérent du domaine métier — plutôt que d'autoriser cette construction puis de la valider après coup par des vérifications effectuées à l'exécution. Ce principe s'appuie directement sur les discriminated unions déjà traitées cette semaine dans ce carnet, ou sur les sealed classes vues précédemment : au lieu de modéliser un contact avec deux champs optionnels « email » et « adresse postale » qui pourraient en théorie être tous les deux vides ou tous les deux remplis en même temps, on modélise directement une union qui n'autorise que les combinaisons réellement valides.

## Pourquoi c'est utile
Valider la cohérence d'une donnée uniquement à l'exécution signifie qu'un développeur peut toujours, par erreur, construire ailleurs dans le code une valeur incohérente que personne n'a pensé à valider à cet endroit précis, et le bug ne se révèle souvent que bien plus tard, loin de sa cause réelle ; en rendant un état incohérent littéralement impossible à écrire dans le système de types, cette classe entière de bugs disparaît définitivement, puisque le compilateur refuse purement et simplement de compiler le code qui tenterait de créer cet état.

## Ressources
- 🎬 [Making Impossible States Impossible](https://www.youtube.com/watch?v=IcgmSRJHu_8) — Richard Feldman, elm-conf 2016 (EN), ~30 min
- 📰 [Designing with types: Making illegal states unrepresentable](https://fsharpforfunandprofit.com/posts/designing-with-types-making-illegal-states-unrepresentable/) — Scott Wlaschin, F# for Fun and Profit (EN), ~12 min de lecture
- 🔗 [Making Illegal States Unrepresentable—In TypeScript](https://chriskrycho.com/journal/making-illegal-states-unrepresentable-in-ts/) — Chris Krycho (EN), ~18 min de lecture

## Exemple ou mini-exercice
Compare deux façons de modéliser un moyen de contact :
```typescript
// Mal conçu : les deux champs optionnels autorisent des états incohérents
type ContactIncoherent = {
  email?: string;
  telephone?: string;
  // rien n'empêche de créer { email: undefined, telephone: undefined } !
};

// Bien conçu : seules les combinaisons valides sont représentables
type Contact =
  | { type: "email"; email: string }
  | { type: "telephone"; telephone: string }
  | { type: "les-deux"; email: string; telephone: string };

function envoyerMessage(contact: Contact): void {
  switch (contact.type) {
    case "email":
      console.log(`Envoi par email à ${contact.email}`);
      break;
    case "telephone":
      console.log(`Appel au ${contact.telephone}`);
      break;
    case "les-deux":
      console.log(`Email à ${contact.email} et appel au ${contact.telephone}`);
      break;
  }
}
```
Avec le type `Contact`, il est tout simplement impossible d'écrire un objet sans aucun moyen de contact : le compilateur TypeScript refuse toute tentative. Essaie d'imaginer, dans un code que tu connais, un champ optionnel qui pourrait être transformé en une union de ce type pour éliminer une combinaison incohérente actuellement possible.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
