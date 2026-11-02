# Les pointeurs de fonctions et les callbacks en C

> Lundi 2 novembre 2026 · Langage & écosystème · Semaine 45

## En 5 lignes
En C, une fonction a elle-même une adresse en mémoire, tout comme une variable, et cette adresse peut être stockée dans un pointeur de fonction. Cela permet de traiter une fonction comme une valeur ordinaire : on peut la passer en argument à une autre fonction, la stocker dans un tableau ou une structure, et l'appeler indirectement via le pointeur. Le cas d'usage le plus classique de la bibliothèque standard est `qsort()`, qui trie un tableau générique en recevant en argument un pointeur vers une fonction de comparaison fournie par l'appelant — permettant ainsi de trier n'importe quel type de données sans que `qsort` ait besoin de connaître à l'avance la logique de comparaison. Cette technique est l'ancêtre direct des callbacks que l'on retrouve dans presque tous les langages modernes (fonctions passées en argument, gestionnaires d'événements, stratégies interchangeables).

## Pourquoi c'est utile
Dès que tu veux rendre une fonction générique en lui laissant décider d'un comportement précis au moment de l'appel (comment comparer deux éléments, que faire quand un événement survient, quelle stratégie appliquer), le pointeur de fonction te permet d'injecter ce comportement depuis l'extérieur plutôt que de le coder en dur — c'est le mécanisme de base derrière les callbacks, les tables de dispatch et l'inversion de contrôle, bien avant que ces mots ne deviennent à la mode dans les langages orientés objet.

## Ressources
- 🎬 [Pointers in C / C++ [Full Course]](https://www.youtube.com/watch?v=zuegQmMdy8M) — freeCodeCamp.org (EN), section « Function Pointers » à partir de 3:02:01, ~12 min
- 📰 [C Function Pointers](https://www.w3schools.com/c/c_functions_pointers.php) — W3Schools (EN), ~10 min de lecture
- 🔗 [qsort - Sort elements of array](https://cplusplus.com/reference/cstdlib/qsort/) — cplusplus.com (EN), ~8 min de lecture

## Exemple ou mini-exercice
Écris une fonction générique `appliquer` qui prend un tableau d'entiers et un pointeur de fonction, et applique cette fonction à chaque élément :
```c
#include <stdio.h>

void appliquer(int tab[], int taille, int (*f)(int)) {
    for (int i = 0; i < taille; i++) {
        printf("%d\n", f(tab[i]));
    }
}

int carre(int x) { return x * x; }
int double_valeur(int x) { return x * 2; }

int main(void) {
    int tab[] = {1, 2, 3, 4};
    appliquer(tab, 4, carre);          // affiche 1, 4, 9, 16
    appliquer(tab, 4, double_valeur);  // affiche 2, 4, 6, 8
    return 0;
}
```
Essaie ensuite d'écrire ta propre version simplifiée de `qsort` pour un tableau d'entiers, en lui passant un pointeur vers une fonction de comparaison `int comparer(int a, int b)`.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
