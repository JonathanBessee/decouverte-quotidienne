# Les smart pointers Box, Rc et Arc

> Lundi 30 novembre 2026 · Langage & écosystème · Semaine 49

## En 5 lignes
En Rust, les smart pointers sont des types qui se comportent comme des pointeurs classiques, mais avec des métadonnées et des capacités supplémentaires. `Box<T>` alloue une valeur sur le tas (heap) plutôt que sur la pile (stack) : il est indispensable pour les types récursifs (une structure qui se contient elle-même indirectement) dont la taille ne pourrait sinon pas être connue à la compilation. `Rc<T>` (Reference Counted) permet d'avoir plusieurs propriétaires d'une même donnée immuable : il compte le nombre de références actives vers cette donnée, et ne la libère de la mémoire que lorsque ce compteur atteint zéro — mais `Rc<T>` n'est volontairement pas thread-safe, pour rester aussi léger que possible dans un contexte mono-thread. `Arc<T>` (Atomically Reference Counted) est l'équivalent thread-safe de `Rc<T>` : il utilise des opérations atomiques pour incrémenter et décrémenter son compteur de références, ce qui le rend utilisable en toute sécurité entre plusieurs threads, au prix d'un léger coût de performance supplémentaire par rapport à `Rc<T>`.

## Pourquoi c'est utile
Dès que tu as besoin qu'une même donnée soit partagée entre plusieurs parties de ton programme sans qu'aucune d'entre elles ne soit la seule propriétaire légitime (un nœud d'arbre référencé par plusieurs parents, une configuration partagée entre plusieurs threads), ces smart pointers te permettent de contourner les règles strictes de propriété unique du compilateur Rust tout en conservant la sécurité mémoire : choisis `Box` pour une allocation simple sur le tas, `Rc` pour un partage mono-thread, ou `Arc` dès que plusieurs threads doivent accéder à la même donnée.

## Ressources
- 🎬 [Crust of Rust: Smart Pointers and Interior Mutability](https://www.youtube.com/watch?v=8O0Nt9qY_vo) — Jon Gjengset (EN), ~2h (couvre Cell, RefCell, Rc, puis Arc/Mutex/RwLock)
- 📰 [Smart Pointers](https://doc.rust-lang.org/book/ch15-00-smart-pointers.html) — The Rust Book, chapitre 15 (EN), ~25 min de lecture
- 🔗 [What are Smart Pointers in Rust? Explained with Code Examples](https://www.freecodecamp.org/news/smart-pointers-in-rust-with-code-examples/) — freeCodeCamp (EN), ~8 min de lecture

## Exemple ou mini-exercice
Compare les trois smart pointers sur un même scénario : plusieurs parties du code doivent lire une configuration partagée.
```rust
use std::rc::Rc;
use std::sync::Arc;

// Rc : partage mono-thread
let config_rc = Rc::new(String::from("mode=production"));
let copie1 = Rc::clone(&config_rc);
let copie2 = Rc::clone(&config_rc);
println!("Références actives : {}", Rc::strong_count(&config_rc)); // 3

// Arc : partage entre threads
let config_arc = Arc::new(String::from("mode=production"));
let config_pour_thread = Arc::clone(&config_arc);
std::thread::spawn(move || {
    println!("Depuis un autre thread : {}", config_pour_thread);
}).join().unwrap();
```
Essaie maintenant de remplacer `Arc` par `Rc` dans le second exemple et observe l'erreur de compilation : le compilateur refuse catégoriquement de laisser un `Rc` traverser une frontière de thread, précisément parce qu'il n'est pas conçu pour être thread-safe.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
