# Les Virtual Threads (Project Loom)

> Lundi 9 novembre 2026 · Langage & écosystème · Semaine 46

## En 5 lignes
Stabilisés dans Java 21 à l'issue du projet Loom, les Virtual Threads sont des threads légers gérés directement par la JVM, plutôt que mappés un pour un sur des threads du système d'exploitation comme les threads classiques (« platform threads »). Leur promesse : écrire du code bloquant classique, au style synchrone parfaitement lisible (`resultat = appelerService()`), tout en obtenant la scalabilité d'une architecture asynchrone. Concrètement, un thread virtuel s'exécute sur un « thread porteur » (carrier thread) tant qu'il effectue du travail CPU ; dès qu'il se bloque sur une opération d'entrée/sortie (un appel réseau, une lecture disque), la JVM le « démonte » automatiquement du thread porteur, libérant ce dernier pour exécuter un autre thread virtuel — puis le « remonte » sur un thread porteur disponible dès que l'opération bloquante se termine. Cela permet de créer littéralement des millions de threads virtuels sans épuiser les ressources système, là où quelques milliers de threads classiques suffisent déjà à saturer une JVM.

## Pourquoi c'est utile
Dès que ton application gère un grand nombre de requêtes concurrentes qui passent la majorité de leur temps à attendre une réponse réseau ou disque (un serveur web classique, un client HTTP qui appelle plusieurs services), les Virtual Threads te permettent de garder un code simple et séquentiel — sans jongler avec des `CompletableFuture` chaînés ou de la programmation réactive — tout en obtenant des performances comparables, voire supérieures, à ces approches asynchrones plus complexes à écrire et à déboguer.

## Ressources
- 🎬 [Loom is Blooming](https://classcentral.com/classroom/youtube-loom-is-blooming-by-jose-paumard-remi-forax-195449) — José Paumard & Rémi Forax, conférence Devoxx (EN), ~50 min
- 📰 [JEP 444: Virtual Threads](https://openjdk.org/jeps/444) — documentation officielle OpenJDK (EN), ~18 min de lecture
- 🔗 [Parallel processing with Virtual Threads — A comparative analysis](https://www.dhaval-shah.com/parallel-processing-virtual-threads-reactor-vs-jdk) — comparatif Virtual Threads vs Project Reactor (EN), ~12 min de lecture

## Exemple ou mini-exercice
Compare la création d'un thread classique et d'un thread virtuel pour exécuter une tâche simple :
```java
// Thread classique (platform thread) — coûteux en grand nombre
Thread.ofPlatform().start(() -> {
    System.out.println("Thread classique : " + Thread.currentThread());
});

// Thread virtuel — quasiment gratuit, même par millions
Thread.ofVirtual().start(() -> {
    System.out.println("Thread virtuel : " + Thread.currentThread());
});

// Exécuteur dédié aux threads virtuels, un par tâche
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 100_000; i++) {
        int id = i;
        executor.submit(() -> {
            Thread.sleep(Duration.ofMillis(100)); // opération bloquante simulée
            return id;
        });
    }
}
```
Essaie de lancer ce dernier bloc avec 100 000 tâches en remplaçant l'exécuteur par un `Executors.newFixedThreadPool(200)` classique, et observe la différence de temps total d'exécution et de consommation mémoire entre les deux approches.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
