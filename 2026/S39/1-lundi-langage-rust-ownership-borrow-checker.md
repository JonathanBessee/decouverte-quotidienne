# L'ownership et le borrow checker en Rust

> Lundi 21 septembre 2026 · Langage & écosystème (Rust) · Semaine 39

## En 5 lignes
Rust n'a ni ramasse-miettes (garbage collector) comme Java ou Python, ni gestion manuelle façon `malloc`/`free` comme en C : à la place, chaque valeur a un unique propriétaire (owner), et quand ce propriétaire sort de portée, la mémoire est libérée automatiquement, sans coût à l'exécution. On peut prêter temporairement l'accès à une valeur via des références — `&T` pour un emprunt en lecture, `&mut T` pour un emprunt en écriture — mais le compilateur (le « borrow checker ») interdit d'avoir plusieurs emprunts mutables simultanés, ou un emprunt mutable en même temps que des emprunts immutables. Cette règle unique suffit à éliminer par construction toute une famille de bugs mémoire : les accès concurrents non protégés (data races) et les références vers une mémoire déjà libérée (use-after-free). Le prix à payer, c'est que Rust déplace ces bugs de l'exécution (où ils causent crashs ou failles de sécurité en C/C++) vers la compilation, où ils deviennent de simples erreurs à corriger avant même de lancer le programme.

## Pourquoi c'est utile
Comprendre l'ownership évite de « se battre contre le compilateur » : la plupart des erreurs de compilation liées au borrow checker signalent un vrai bug potentiel que d'autres langages laisseraient passer silencieusement jusqu'en production.

## Ressources
- 🎬 [Rust's Borrow Checker Finally Makes Sense](https://www.youtube.com/watch?v=g2QTnlv3gBw) — YouTube (EN), ~15 min
- 📰 [Understanding Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html) — The Rust Book, documentation officielle (EN), ~20 min de lecture
- 🔗 [Rust Ownership and Borrowing Explained: A Visual Guide](https://rustify.rs/articles/rust-ownership-borrowing-explained) — Rustify (EN), ~10 min

## Exemple ou mini-exercice
Ce code ne compile pas :
```rust
let s1 = String::from("hello");
let s2 = s1; // s1 est "déplacé" (move) dans s2
println!("{}", s1); // erreur : s1 n'est plus valide ici
```
Corrige-le de deux façons différentes — d'abord avec `s1.clone()`, puis avec un emprunt `&s1` — et observe la différence de coût et de comportement entre les deux solutions.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
