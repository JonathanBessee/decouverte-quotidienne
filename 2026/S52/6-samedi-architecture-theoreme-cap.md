# Le théorème CAP

> Samedi 26 décembre 2026 · Architecture logicielle · Semaine 52

## En 5 lignes
Formulé par Eric Brewer en 2000 puis formellement démontré en 2002 par Seth Gilbert et Nancy Lynch, le théorème CAP énonce qu'un système distribué de stockage de données ne peut garantir simultanément que deux des trois propriétés suivantes : la Cohérence (Consistency, toute lecture renvoie la donnée la plus récemment écrite, quel que soit le nœud interrogé), la Disponibilité (Availability, chaque requête reçoit une réponse, sans garantie absolue qu'elle corresponde à la donnée la plus récente), et la Tolérance au Partitionnement (Partition tolerance, le système continue de fonctionner même lorsque la communication réseau entre certains de ses nœuds est coupée). Puisqu'un partitionnement réseau finit toujours, tôt ou tard, par survenir dans un vrai système distribué déployé sur plusieurs machines, la Tolérance au Partitionnement n'est en réalité pas vraiment un choix mais une contrainte à accepter ; le véritable arbitrage se joue donc entre Cohérence et Disponibilité au moment précis où une partition survient — d'où les catégories CP (privilégiant la cohérence, quitte à refuser de répondre) et AP (privilégiant la disponibilité, quitte à renvoyer une donnée potentiellement obsolète) utilisées pour classer les bases de données distribuées.

## Pourquoi c'est utile
Comprendre ce théorème évite de chercher une base de données distribuée parfaite qui n'existe pas : dès qu'on choisit un système distribué (par exemple pour répartir la charge sur plusieurs centres de données), on accepte implicitement un compromis entre toujours avoir une réponse disponible et avoir la garantie que cette réponse est bien la donnée la plus à jour — et savoir lequel de ces deux compromis convient à son cas d'usage (un panier d'achat tolère mieux une incohérence temporaire qu'un solde bancaire) oriente directement le choix de la technologie de stockage.

## Ressources
- 🎬 [CAP Theorem Explained](https://roadmap.sh/videos/cap-theorem-explained) — Kamran Ahmed, roadmap.sh (EN), ~3 min
- 📰 [CAP Twelve Years Later: How the "Rules" Have Changed](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/) — Eric Brewer, InfoQ / IEEE Computer (EN), ~11 min de lecture
- 🔗 [Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services](https://www.comp.nus.edu.sg/~gilbert/pubs/BrewersConjecture-SigAct.pdf) — Seth Gilbert & Nancy Lynch, ACM SIGACT News, 2002 (EN), ~18 min de lecture

## Exemple ou mini-exercice
Imagine un système distribué de panier d'achat répliqué sur deux centres de données, séparés par une coupure réseau temporaire :
```
# Approche CP (cohérence privilégiée) :
# Si les deux centres ne peuvent plus se synchroniser,
# le système refuse les écritures plutôt que de risquer une incohérence.
ecrire_panier(utilisateur, article) → ERREUR "service temporairement indisponible"

# Approche AP (disponibilité privilégiée) :
# Le système continue d'accepter les écritures sur chaque centre séparément,
# quitte à devoir réconcilier les deux paniers une fois la connexion rétablie.
ecrire_panier(utilisateur, article) → OK (écrit localement, synchronisé plus tard)
```
Pour chacun de ces deux choix, réfléchis à ce qui se passerait concrètement pour l'utilisateur si la coupure réseau durait dix minutes : quelle approche préférerais-tu pour un panier d'achat, et laquelle choisirais-tu à la place pour un solde de compte bancaire ?

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
