# La Composition API de Vue.js

> Lundi 16 novembre 2026 · Langage & écosystème · Semaine 47

## En 5 lignes
La Composition API, introduite avec Vue 3, est une alternative à l'Options API historique de Vue.js (les sections `data`, `methods`, `computed` séparées) pour organiser la logique d'un composant. Elle repose sur deux fonctions fondamentales : `ref()`, qui rend réactive une valeur primitive (un nombre, une chaîne de caractères), et `reactive()`, qui rend réactif un objet entier. Ces fonctions s'utilisent directement dans la fonction `setup()` ou, de façon encore plus concise, dans un bloc `<script setup>` placé en tête du composant — sans avoir besoin d'écrire explicitement de fonction `setup()` ni de `return`. L'avantage principal sur l'Options API : la logique liée à une même fonctionnalité (son état, ses fonctions, ses effets) peut être regroupée au même endroit dans le fichier, plutôt qu'éclatée entre plusieurs sections distinctes, ce qui facilite aussi grandement sa réutilisation entre composants via des « composables » — des fonctions qui encapsulent un comportement réactif réutilisable.

## Pourquoi c'est utile
Dès que ton composant Vue grossit et que tu dois retenir qu'une variable de `data` est liée à une méthode précise et à un `computed` donné, mais que chacun est défini dans une section différente du fichier, la Composition API te permet de regrouper tout ce qui concerne une même fonctionnalité au même endroit — et surtout, d'extraire cette logique dans un composable réutilisable dans d'autres composants, sans avoir à dupliquer ni à passer par un mixin (l'ancienne solution de Vue 2, connue pour ses conflits de noms).

## Ressources
- 🎬 [Vue.js 3 Tutorial — The Composition API (Part 1 & 2)](https://www.youtube.com/@NetNinja) — The Net Ninja, Shaun Pelling (EN), ~15 min
- 📰 [Composition API FAQ](https://vuejs.org/guide/extras/composition-api-faq) et [`<script setup>`](https://vuejs.org/api/sfc-script-setup) — documentation officielle Vue.js (EN, traduction FR sur fr.vuejs.org), ~15 min de lecture
- 🔗 [vueuse/vueuse](https://github.com/vueuse/vueuse) — collection de plus de 200 composables Vue 3 prêts à l'emploi, Anthony Fu et al. (EN), ~20 min d'exploration

## Exemple ou mini-exercice
Compare la même fonctionnalité (un compteur) écrite avec l'Options API puis avec la Composition API :
```vue
<!-- Options API -->
<script>
export default {
  data() { return { compte: 0 } },
  methods: { incrementer() { this.compte++ } }
}
</script>

<!-- Composition API avec <script setup> -->
<script setup>
import { ref } from 'vue'
const compte = ref(0)
function incrementer() { compte.value++ }
</script>

<template>
  <button @click="incrementer">Compte : {{ compte }}</button>
</template>
```
Extrais maintenant cette logique de compteur dans un composable réutilisable `useCompteur.js` (une simple fonction qui retourne `{ compte, incrementer }`), puis importe-le dans deux composants différents pour vérifier qu'ils peuvent chacun avoir leur propre compteur indépendant.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
