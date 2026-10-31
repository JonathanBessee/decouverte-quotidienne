# Le Domain-Driven Design et les Bounded Contexts

> Samedi 31 octobre 2026 · Architecture logicielle · Semaine 44

## En 5 lignes
Le Domain-Driven Design (DDD), popularisé par Eric Evans, propose de structurer un système logiciel autour du domaine métier plutôt qu'autour de considérations purement techniques. Au cœur du DDD se trouve le concept de « Bounded Context » (contexte borné) : une frontière explicite à l'intérieur de laquelle un modèle métier donné et son vocabulaire (le « langage omniprésent », ou ubiquitous language) restent cohérents et non ambigus. En dehors de cette frontière, le même terme métier peut désigner autre chose — un « Client » dans le contexte de la facturation n'a pas forcément les mêmes attributs ni le même comportement qu'un « Client » dans le contexte du support après-vente, même s'il s'agit de la même personne réelle. Plutôt que de forcer un modèle unique et universel qui finit toujours par devenir incohérent à mesure que le système grossit, le DDD accepte plusieurs modèles distincts coexistants, chacun valide et cohérent dans son propre contexte borné, avec des mécanismes explicites de traduction entre eux lorsqu'ils doivent communiquer.

## Pourquoi c'est utile
Dès qu'une équipe se retrouve à débattre sans fin de la définition « correcte » d'un concept métier qui semble se contredire selon l'endroit du système où on l'utilise, les Bounded Contexts permettent d'arrêter de chercher un modèle unique universel et d'accepter explicitement que chaque contexte a sa propre définition légitime — ce qui réduit considérablement la complexité accidentelle issue de modèles trop génériques essayant de tout représenter à la fois.

## Ressources
- 🎬 [Bounded Contexts](https://www.youtube.com/watch?v=am-HXycfalo) — Eric Evans, DDD Europe 2020 (EN), ~34 min
- 📰 [BoundedContext](https://martinfowler.com/bliki/BoundedContext.html) — Martin Fowler (EN), ~5 min de lecture
- 🔗 [Bounded Context in DDD Explained With Examples](https://milanjovanovic.tech/blog/bounded-context-ddd-explained) — Milan Jovanovic (EN), ~8 min de lecture

## Exemple ou mini-exercice
Prends le terme métier « Commande » dans une application e-commerce et identifie comment son sens change selon le contexte :
```
Contexte "Panier et paiement" :
  Commande = { articles, prix_total, methode_paiement, statut_paiement }

Contexte "Logistique et expédition" :
  Commande = { adresse_livraison, poids_colis, transporteur, statut_expedition }

Contexte "Service client" :
  Commande = { historique_contacts, reclamations, numero_commande_affiche }
```
Remarque qu'aucune de ces trois représentations n'est « la vraie » — chacune est la représentation correcte et suffisante pour son propre contexte borné. Identifie, dans un projet que tu connais, un terme métier qui prend des sens différents selon la partie du code où il apparaît, et dessine les frontières naturelles entre ces contextes.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
