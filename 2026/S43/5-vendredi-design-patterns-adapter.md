# Le pattern Adapter

> Vendredi 23 octobre 2026 · Design Patterns · Semaine 43

## En 5 lignes
L'Adapter est un patron de conception structurel qui permet à deux interfaces incompatibles de collaborer, en plaçant un objet intermédiaire — l'adaptateur — qui traduit les appels d'une interface vers l'autre. L'exemple classique : une classe `ImprimanteLegacy` expose une méthode `imprimerAncienFormat(String texte)`, mais ton code moderne attend une interface `Imprimante` avec une méthode `imprimer(Document doc)`. Plutôt que de modifier la classe legacy (parfois impossible, si c'est une bibliothèque externe) ou tout ton code appelant, tu crées un `AdaptateurImprimante` qui implémente l'interface moderne et délègue, en interne, vers l'ancienne méthode en effectuant la conversion nécessaire. On confond souvent l'Adapter avec le Decorator car les deux enveloppent un objet et délèguent des appels — mais leur intention diffère : l'Adapter change l'interface pour la rendre compatible avec autre chose, tandis que le Decorator garde la même interface et y ajoute simplement du comportement.

## Pourquoi c'est utile
Dès que tu dois intégrer une bibliothèque tierce, une API externe ou du code legacy dont l'interface ne correspond pas à celle que ton application attend, l'Adapter isole cette incompatibilité dans une seule classe dédiée, sans avoir à modifier ni le code externe (souvent impossible) ni ton propre code métier pour qu'il s'adapte à une interface qui n'est pas la sienne.

## Ressources
- 📰 [Adaptateur](https://refactoring.guru/fr/design-patterns/adapter) — Refactoring Guru (FR), ~8 min de lecture
- 📰 [Adapter Pattern](https://www.baeldung.com/kotlin/adapter-pattern) — Baeldung, exemple Kotlin (EN), ~8 min de lecture
- 🔗 [Adapter vs Decorator vs Facade vs Proxy Pattern Java](https://javarevisited.blogspot.com/2015/01/adapter-vs-decorator-vs-facade-vs-proxy-pattern-java.html) — Javarevisited (EN), ~10 min de lecture

## Exemple ou mini-exercice
Intègre une bibliothèque legacy incompatible sans la modifier ni modifier ton code appelant :
```java
// Interface attendue par ton application moderne
interface Imprimante {
    void imprimer(String contenu);
}

// Classe legacy, impossible à modifier (bibliothèque tierce)
class ImprimanteLegacy {
    void imprimerAncienFormat(byte[] donnees) { /* ... */ }
}

// L'adaptateur fait le pont entre les deux
class AdaptateurImprimanteLegacy implements Imprimante {
    private ImprimanteLegacy legacy = new ImprimanteLegacy();

    public void imprimer(String contenu) {
        legacy.imprimerAncienFormat(contenu.getBytes());
    }
}
```
Ton code appelant n'utilise que l'interface `Imprimante`, sans jamais savoir qu'une conversion a lieu en coulisses.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
