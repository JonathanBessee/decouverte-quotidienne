# Approfondissement : Le couplage et la cohésion

> Dimanche 13 décembre 2026 · Approfondissement · Semaine 50
> Fiche source : [4-jeudi-poo-couplage-cohesion.md](4-jeudi-poo-couplage-cohesion.md)

## Pourquoi ce sujet cette semaine
Aucune case ⭐ n'a été cochée sur les six fiches de code de la semaine 50 (l'alignement mémoire en C, hyperfine, mise, le couplage et la cohésion, le pattern Composite, l'Anti-Corruption Layer). J'ai donc sélectionné moi-même le sujet le plus riche à creuser. Le couplage et la cohésion se distinguent par l'existence d'un livre de référence entièrement construit autour de cette idée (*A Philosophy of Software Design* de John Ousterhout), d'une conférence devenue culte sur la gestion de la complexité logicielle (« Simple Made Easy » de Rich Hickey), et d'un cadre théorique historique bien formalisé (les principes GRASP de Craig Larman) qui permet d'aller bien au-delà de la définition de base déjà vue dans la fiche source.

## Rappel express
- Le couplage mesure à quel point les modules d'un système dépendent les uns des autres ; un couplage fort propage les changements en cascade.
- La cohésion mesure à quel point les responsabilités regroupées dans une même classe sont réellement liées entre elles par un objectif commun.
- L'objectif recherché est un couplage faible combiné à une forte cohésion, les deux se renforçant généralement l'un l'autre.

## Plan d'exploration
1. **Resituer le couplage dans un cadre théorique plus large de gestion de la complexité** : lire les premiers chapitres de *A Philosophy of Software Design* de John Ousterhout (2ᵉ édition, Yaknyam Press, 2021), qui traite le couplage comme l'une des causes principales de la complexité logicielle, aux côtés de la dépendance et de l'obscurité du code.
2. **Comprendre la distinction fondamentale entre complexité accidentelle et complexité essentielle** : regarder la conférence « Simple Made Easy » de Rich Hickey (Strange Loop, 2011), qui démontre que beaucoup de ce qu'on appelle « complexité » en logiciel vient en réalité d'un couplage artificiel (« complecting ») entre des concepts qui pourraient rester indépendants.
3. **Formaliser la pratique avec un cadre historique de référence** : étudier le chapitre « GRASP » de *Applying UML and Patterns* de Craig Larman, qui a le premier systématisé le faible couplage et la forte cohésion comme deux des principes fondamentaux d'attribution des responsabilités entre objets.

## Pour aller vraiment loin
- 📖 John K. Ousterhout, *A Philosophy of Software Design* (2ᵉ édition, Yaknyam Press, 2021, EN)
- 🎬 [Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy/) — Rich Hickey, Strange Loop 2011 (EN), ~62 min ; voir aussi [la conférence de John Ousterhout à Talks at Google](https://www.youtube.com/watch?v=bmSAYlu0NcY) (2018, ~1h, EN)
- 📰 Craig Larman, *Applying UML and Patterns* (3ᵉ édition, Pearson, 2004) — chapitre 17, « GRASP: Designing Objects with Responsibilities »

## Sujets voisins
1. La loi de Conway, qui observe que la structure organisationnelle d'une équipe se reflète inévitablement dans la structure (et donc le couplage) du logiciel qu'elle produit.
2. Le concept de « complecting » de Rich Hickey : l'idée que la complexité logicielle vient souvent du fait d'entrelacer (complect) des notions qui devraient rester simples et indépendantes, plutôt que de la quantité de code elle-même.
3. Les métriques logicielles automatisées de couplage (comme le couplage afférent/efférent, CBO) que certains outils d'analyse statique calculent directement sur une base de code existante, pour repérer objectivement les classes les plus à risque.

## Mini-projet
Reprends l'exemple de la fiche source (`CalculateurTotal`, `NotificateurEmail`, `GenerateurFacture`, `JournalAudit`) et calcule, pour la version « avant » (`GestionCommande` monolithique) et la version « après » (classes séparées), le nombre de classes qui devraient être modifiées si l'on change le format d'export des factures de PDF vers HTML. Documente cette comparaison dans un court compte-rendu, puis essaie d'appliquer les principes GRASP (notamment « Low Coupling » et « High Cohesion ») à une classe de ton propre code qui te semble aujourd'hui faire « un peu trop de choses à la fois ».

## Ma synthèse


---
- [ ] 💛 Favori
