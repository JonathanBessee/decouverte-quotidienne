# L'undefined behavior en C

> Lundi 28 septembre 2026 · Langage & écosystème (C) · Semaine 40

## En 5 lignes
En C, certaines opérations — déborder un tableau, déréférencer un pointeur nul, faire déborder un entier signé, utiliser une variable non initialisée — ne sont pas de simples erreurs signalées à l'exécution : elles relèvent de l'« undefined behavior » (UB), un comportement que la norme du langage laisse totalement indéfini. Concrètement, cela signifie que le compilateur a le droit de supposer qu'un tel cas ne se produira jamais dans ton programme, et peut donc l'exploiter pour optimiser le code — y compris en supprimant purement et simplement des blocs de code entiers qui ne seraient utiles qu'en cas d'UB, ou en produisant un résultat radicalement différent selon la version du compilateur, le niveau d'optimisation, voire la météo. Un code contenant de l'UB peut ainsi fonctionner parfaitement pendant des années, puis se comporter de façon complètement différente après une simple mise à jour du compilateur, sans qu'aucune ligne du code source n'ait changé. C'est historiquement un choix délibéré des concepteurs de C : autoriser cette zone grise a permis de produire des compilateurs très performants sur une grande variété de machines, au prix d'une classe entière de bugs difficiles à détecter.

## Pourquoi c'est utile
Comprendre l'UB explique des bugs autrement inexplicables (« ça marchait avant la mise à jour du compilateur ! ») et pousse à utiliser systématiquement des outils comme les sanitizers (`-fsanitize=undefined`) ou Valgrind, qui détectent ces comportements avant qu'ils ne deviennent des failles de sécurité en production.

## Ressources
- 🎬 [Undefined Behavior in C Explained with Examples](https://www.youtube.com/watch?v=2RxVEzuAl_o) — YouTube (EN), ~10 min
- 📰 [La question du comportement indéfini (Undefined Behavior)](https://h-deb.ca/Sujets/Developpement/Comportement_indefini.html) — h-deb.ca (FR), ~15 min de lecture
- 🔗 [Undefined behavior](https://en.cppreference.com/c/language/behavior) — cppreference.com (EN), référence, ~10 min

## Exemple ou mini-exercice
```c
int tableau[5] = {1, 2, 3, 4, 5};
printf("%d\n", tableau[10]); // lecture hors limites : undefined behavior
```
Ce code peut afficher n'importe quelle valeur, planter, ou sembler fonctionner normalement — rien ne le garantit. Compile ce genre d'exemple avec `gcc -fsanitize=undefined -fsanitize=address` et observe comment le sanitizer détecte immédiatement le dépassement, là où une compilation classique l'aurait laissé passer silencieusement.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
