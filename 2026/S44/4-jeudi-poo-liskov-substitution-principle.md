# Le principe de substitution de Liskov (LSP)

> Jeudi 29 octobre 2026 · Conception orientée objet · Semaine 44

## En 5 lignes
Troisième principe SOLID, le Liskov Substitution Principle énonce qu'un objet d'une sous-classe doit pouvoir remplacer un objet de sa classe de base n'importe où dans le code, sans altérer le comportement attendu par le code appelant. L'exemple classique du problème : une classe `Carre` qui hérite de `Rectangle` semble logique mathématiquement (un carré est un rectangle particulier), mais si `Rectangle` expose des méthodes séparées `definirLargeur()` et `definirHauteur()`, alors `Carre` doit forcer les deux dimensions à rester égales — violant ainsi l'attente implicite du code appelant que modifier la largeur seule ne change pas la hauteur. Le code qui fonctionne parfaitement avec un `Rectangle` peut alors se comporter de façon inattendue avec un `Carre`, même si l'héritage est syntaxiquement correct. Un autre exemple classique : une classe `Autruche` qui hérite de `Oiseau` et doit lever une exception sur une méthode `voler()` héritée — un signal fort qu'elle ne respecte pas le contrat implicite de sa classe de base.

## Pourquoi c'est utile
Dès qu'une sous-classe doit lever une exception sur une méthode héritée, laisser une méthode vide sans effet, ou introduire une condition spéciale dans le code appelant selon le type concret manipulé, c'est le signe que la hiérarchie d'héritage viole le LSP — et que le code appelant ne peut plus traiter toutes les sous-classes de façon uniforme comme il devrait pouvoir le faire.

## Ressources
- 🎬 [Liskov Substitution Principle](https://youtu.be/7hXi0N1oWFU) — Christopher Okhravi (EN), ~20 min
- 📰 [Liskov Substitution Principle](https://www.baeldung.com/cs/liskov-substitution-principle) — Baeldung on Computer Science (EN), ~9 min de lecture
- 🔗 [SOLID Design: The Liskov Substitution Principle](https://blog.ndepend.com/solid-design-the-liskov-substitution-principle/) — NDepend Blog (EN), ~7 min de lecture — sur les signaux de violation (exceptions inattendues dans les sous-classes)

## Exemple ou mini-exercice
Remplace cette hiérarchie qui viole le LSP :
```java
class Rectangle {
    void definirLargeur(int l) { this.largeur = l; }
    void definirHauteur(int h) { this.hauteur = h; }
}

class Carre extends Rectangle {
    void definirLargeur(int l) { this.largeur = l; this.hauteur = l; } // surprise !
    void definirHauteur(int h) { this.largeur = h; this.hauteur = h; } // surprise !
}
```
par une abstraction commune qui n'impose pas de fausse relation d'héritage :
```java
interface Forme {
    int aire();
}

class Rectangle implements Forme {
    Rectangle(int largeur, int hauteur) { /* ... */ }
    public int aire() { return largeur * hauteur; }
}

class Carre implements Forme {
    Carre(int cote) { /* ... */ }
    public int aire() { return cote * cote; }
}
```
Vérifie qu'aucune méthode d'aucune des deux classes n'a besoin de lever une exception ou de se comporter différemment de ce qu'attendrait un code manipulant uniquement l'interface `Forme`.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
