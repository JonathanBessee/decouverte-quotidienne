# La loi de Déméter

> Jeudi 1er octobre 2026 · Conception orientée objet · Semaine 40

## En 5 lignes
La loi de Déméter (ou principe de connaissance minimale), formulée en 1987, se résume en une phrase : « ne parle qu'à tes amis immédiats, pas aux amis de tes amis ». Concrètement, un objet ne devrait appeler des méthodes que sur lui-même, sur les objets qu'on lui passe en paramètre, sur ceux qu'il crée lui-même, ou sur ses propres composants directs — jamais en traversant plusieurs objets à la suite. Le signe classique d'une violation, c'est le « train wreck » : une chaîne d'appels comme `commande.getClient().getAdresse().getVille().getCodePostal()`, où l'objet appelant doit connaître toute la structure interne de `Client`, d'`Adresse`, et de leurs propres composants pour arriver au bout. Le problème, c'est le couplage que ça crée : si un jour `Adresse` change sa façon de stocker la ville, il faut potentiellement corriger du code dans toutes les classes qui faisaient ce genre de chaîne, bien au-delà de `Client` lui-même.

## Pourquoi c'est utile
Respecter cette loi rend le code beaucoup plus résistant aux changements internes d'une classe : une classe qui ne révèle que ce qui est nécessaire à travers ses propres méthodes (plutôt que de laisser fouiller dans sa structure interne) peut changer sa structure interne sans casser tout le code qui l'utilise.

## Ressources
- 📰 [Loi de Déméter](https://fr.wikipedia.org/wiki/Loi_de_D%C3%A9m%C3%A9ter) — Wikipédia FR, ~8 min de lecture
- 📰 [Law of Demeter : le principe qui découple vraiment votre code](https://lapolaris.fr/blog/principe-law-of-demeter-loi-demeter) — LaPolaris (FR), ~10 min de lecture
- 🔗 [La loi de Déméter : votre code enfin désentravé](https://www.united-solutions.fr/loi-de-demeter/) — United Solutions (FR), ~8 min

## Exemple ou mini-exercice
Remplace ce « train wreck » :
```
ville = commande.getClient().getAdresse().getVille();
```
par une méthode qui délègue la responsabilité à chaque objet concerné :
```
ville = commande.getVilleClient();
// qui appelle en interne client.getVilleLivraison()
// qui appelle en interne adresse.getVille()
```
Cherche une chaîne d'appels similaire dans ton propre code, et extrais une méthode intermédiaire à chaque niveau pour que personne n'ait plus besoin de « traverser » plus d'un objet à la fois.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
