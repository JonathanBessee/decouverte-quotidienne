# Les records en Java

> Lundi 5 octobre 2026 · Langage & écosystème (Java) · Semaine 41

## En 5 lignes
Introduits en preview avec Java 14 et stabilisés dans Java 16, les records sont un type de classe spécial conçu pour représenter des données immuables de façon concise. Là où une classe « porteuse de données » classique nécessite d'écrire à la main constructeur, getters, `equals()`, `hashCode()` et `toString()`, une seule ligne `record Point(int x, int y) {}` génère automatiquement tout cela. Les champs d'un record sont finaux (donc immuables) par construction, et deux instances avec les mêmes valeurs sont automatiquement égales via `equals()` — exactement le comportement qu'on attend d'un Value Object. On peut y ajouter des méthodes, des validations dans un constructeur personnalisé (le « constructeur canonique »), ou implémenter des interfaces, mais pas hériter d'une autre classe ni ajouter de champs d'instance mutables.

## Pourquoi c'est utile
Dès que tu écris une classe dont le seul rôle est de porter un groupe de valeurs liées (un DTO, un retour de méthode à plusieurs champs, une clé de cache composite), un record élimine le code répétitif et rend l'intention explicite : « ceci est une donnée immuable, pas un objet avec un comportement mutable ».

## Ressources
- 🎬 [Records In Java - Full Tutorial - The Best New Java Feature You're Not Using](https://www.youtube.com/watch?v=gJ9DYC-jswo) — Coding with John (EN), ~14 min
- 📰 [JEP 395: Records](https://openjdk.org/jeps/395) — OpenJDK, documentation officielle (EN), ~10 min de lecture
- 🔗 [Java Record vs. Lombok](https://www.baeldung.com/java-record-vs-lombok) — Baeldung (EN), ~6 min de lecture

## Exemple ou mini-exercice
Remplace cette classe verbeuse :
```java
public final class Point {
    private final int x;
    private final int y;
    public Point(int x, int y) { this.x = x; this.y = y; }
    public int getX() { return x; }
    public int getY() { return y; }
    // + equals(), hashCode(), toString() à écrire à la main...
}
```
par :
```java
public record Point(int x, int y) {}
```
Ajoute ensuite une validation dans un constructeur canonique personnalisé pour refuser des coordonnées négatives :
```java
public record Point(int x, int y) {
    public Point {
        if (x < 0 || y < 0) throw new IllegalArgumentException("Coordonnées négatives interdites");
    }
}
```

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
