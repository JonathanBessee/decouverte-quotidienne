# Les traits en Rust

> Lundi 26 octobre 2026 · Langage & écosystème (Rust) · Semaine 44

## En 5 lignes
Un trait en Rust définit un ensemble de méthodes qu'un type peut implémenter, un peu comme une interface dans d'autres langages orientés objet — mais avec des capacités supplémentaires. Un trait peut fournir une implémentation par défaut pour certaines de ses méthodes (que les types l'implémentant peuvent garder ou surcharger), et on peut l'utiliser comme contrainte générique (« trait bound ») pour exiger qu'un type générique implémente certaines capacités précises, sans savoir à l'avance de quel type concret il s'agira. Par exemple, `fn afficher<T: Affichable>(item: T)` accepte n'importe quel type qui implémente le trait `Affichable`, sans que la fonction ait besoin de connaître ce type à l'avance. Contrairement à l'héritage de classes, un même type peut implémenter plusieurs traits indépendants, et les traits peuvent aussi être implémentés après coup sur des types qui ne t'appartiennent pas (avec certaines restrictions, la « règle de cohérence »).

## Pourquoi c'est utile
Dès que tu veux écrire une fonction ou une structure générique qui doit fonctionner avec plusieurs types différents mais qui ont tous un comportement commun (être comparables, être affichables, être sérialisables), les traits te permettent d'exprimer cette contrainte précisément à la compilation, sans sacrifier ni la sécurité de typage ni la flexibilité.

## Ressources
- 📘 [Traits: Defining Shared Behavior](https://doc.rust-lang.org/book/ch10-02-traits.html) — The Rust Programming Language, chapitre 10.2, documentation officielle (EN), ~15 min de lecture
- 📊 [Comparing Rust Traits to Interfaces in Other OOP Languages](https://www.slingacademy.com/article/comparing-rust-traits-to-interfaces-in-other-oop-languages/) — Sling Academy (EN), ~8 min de lecture
- 🔗 [Wth is a trait in Rust](https://francescociulla.substack.com/p/wth-is-a-trait-in-rust) — Francesco Ciulla (EN), ~8 min de lecture

## Exemple ou mini-exercice
Définis un trait avec une implémentation par défaut, puis surcharge-le pour un type spécifique :
```rust
trait Saluer {
    fn nom(&self) -> String;

    fn saluer(&self) -> String {
        format!("Bonjour, je suis {} !", self.nom())
    }
}

struct Personne { nom: String }
impl Saluer for Personne {
    fn nom(&self) -> String { self.nom.clone() }
    // garde l'implémentation par défaut de saluer()
}

struct Robot;
impl Saluer for Robot {
    fn nom(&self) -> String { "Unité 42".to_string() }
    fn saluer(&self) -> String { "BEEP BOOP SALUTATIONS".to_string() }
}
```
Écris ensuite une fonction générique `fn accueillir<T: Saluer>(entite: &T)` qui appelle `saluer()` sur n'importe quel type implémentant `Saluer`, sans connaître à l'avance s'il s'agit d'une `Personne` ou d'un `Robot`.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
