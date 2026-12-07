# L'alignement mémoire et le padding des structures en C

> Lundi 7 décembre 2026 · Langage & écosystème · Semaine 50

## En 5 lignes
En C, le compilateur ne place pas forcément les champs d'une structure (`struct`) les uns juste après les autres en mémoire : il insère souvent des octets de remplissage invisibles (le « padding ») pour que chaque champ commence à une adresse alignée sur sa propre taille — un `int` de 4 octets doit démarrer à une adresse multiple de 4, un `double` de 8 octets à une adresse multiple de 8, etc. Cette contrainte existe parce que certains processeurs lisent la mémoire plus lentement, voire plantent, quand une donnée n'est pas correctement alignée. Conséquence concrète : `sizeof(ma_structure)` peut être nettement plus grand que la simple somme des tailles de ses champs, et l'ordre dans lequel on déclare ces champs change réellement la taille finale de la structure en mémoire — déclarer d'abord les plus gros types (`double`, `long`) puis les plus petits (`char`, `short`) minimise généralement le padding nécessaire.

## Pourquoi c'est utile
Dans un programme qui manipule des millions de structures identiques (un tableau d'objets, un fichier binaire structuré, un protocole réseau), un padding mal maîtrisé peut gonfler significativement l'empreinte mémoire totale et le trafic réseau ; réordonner simplement les champs d'une structure, sans changer une seule ligne de logique métier, peut réduire sa taille de façon mesurable.

## Ressources
- 📰 [Padding and Alignment of Structure Members](https://learn.microsoft.com/en-us/cpp/c-language/padding-and-alignment-of-structure-members) — Microsoft Learn, documentation officielle (EN), ~7 min de lecture
- 📰 [The Lost Art of Structure Packing](http://www.catb.org/esr/structure-packing/) — Eric S. Raymond (EN), ~25 min de lecture
- 🔗 [pahole(1)](https://man.archlinux.org/man/pahole.1.en) — outil Linux qui affiche concrètement les trous de padding d'un binaire compilé (EN), ~10 min de lecture

## Exemple ou mini-exercice
Compare la taille de deux structures contenant exactement les mêmes champs, dans un ordre différent :
```c
#include <stdio.h>

struct MalOrdonnee {
    char a;      // 1 octet
    double b;    // 8 octets
    char c;      // 1 octet
};

struct BienOrdonnee {
    double b;    // 8 octets
    char a;      // 1 octet
    char c;      // 1 octet
};

int main(void) {
    printf("MalOrdonnee : %zu octets\n", sizeof(struct MalOrdonnee));   // 24 sur la plupart des systèmes 64 bits
    printf("BienOrdonnee : %zu octets\n", sizeof(struct BienOrdonnee)); // 16
    return 0;
}
```
Essaie ensuite de prédire, avant de compiler, combien d'octets de padding chaque version contient, puis vérifie avec l'outil `pahole` sur le binaire compilé si tu es sous Linux.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
