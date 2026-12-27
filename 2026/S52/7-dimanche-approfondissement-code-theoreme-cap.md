# Approfondissement : Le théorème CAP

> Dimanche 27 décembre 2026 · Approfondissement · Semaine 52
> Fiche source : [6-samedi-architecture-theoreme-cap.md](6-samedi-architecture-theoreme-cap.md)

## Pourquoi ce sujet cette semaine
Aucune case ⭐ n'a été cochée sur les six fiches de code de la semaine 52 (les discriminated unions TypeScript, just, ngrok, rendre les états illégaux impossibles à représenter, le pattern Mediator, le théorème CAP). J'ai donc sélectionné moi-même le sujet le plus riche à creuser. Le théorème CAP se distingue par l'existence d'un livre de référence devenu incontournable (*Designing Data-Intensive Applications*), d'un outil de test réel qui a révélé que des bases de données célèbres ne tenaient pas toujours leurs promesses de cohérence (Jepsen), et d'un débat académique encore actif sur les limites du théorème lui-même — de quoi dépasser largement la simple définition vue dans la fiche source.

## Rappel express
- Un système distribué ne peut garantir simultanément Cohérence, Disponibilité et Tolérance au Partitionnement.
- La Tolérance au Partitionnement n'étant pas vraiment un choix (les coupures réseau finissent toujours par arriver), l'arbitrage réel se joue entre Cohérence et Disponibilité.
- Ce choix catégorise les bases de données distribuées en CP (privilégiant la cohérence) ou AP (privilégiant la disponibilité).

## Plan d'exploration
1. **Resituer le théorème CAP dans le cadre théorique complet des systèmes distribués** : lire le chapitre 9 (« Consistency and Consensus ») de *Designing Data-Intensive Applications* de Martin Kleppmann (O'Reilly, 2017), l'ouvrage de référence le plus largement recommandé sur la conception de systèmes de données distribués.
2. **Confronter la théorie à la réalité des bases de données en production** : étudier les rapports Jepsen de Kyle Kingsbury (jepsen.io/analyses), en particulier les analyses successives de MongoDB (2013, 2020), qui ont révélé que certaines bases de données ne respectaient pas toujours, en pratique, les garanties de cohérence qu'elles annonçaient officiellement.
3. **Comprendre les limites du théorème CAP lui-même** : lire l'article « A Critique of the CAP Theorem » de Martin Kleppmann (arXiv, 2015) et l'article fondateur de Daniel Abadi sur le modèle PACELC, qui ajoute au débat la dimension de la latence, souvent plus déterminante en pratique que la disponibilité stricte décrite par CAP.

## Pour aller vraiment loin
- 📖 Martin Kleppmann, *Designing Data-Intensive Applications* (O'Reilly, 2017, 616 p., EN) — chapitre 9
- 🎬 [Analyses Jepsen de bases de données réelles](https://jepsen.io/analyses) — Kyle Kingsbury (EN), plusieurs rapports gratuits (ex. MongoDB 2013 et 2020)
- 📰 [A Critique of the CAP Theorem](https://arxiv.org/pdf/1509.05393) — Martin Kleppmann (EN), ~15 min de lecture ; voir aussi [Consistency Tradeoffs in Modern Distributed Database System Design](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf) (modèle PACELC), Daniel Abadi (EN)

## Sujets voisins
1. Le modèle PACELC, qui étend le théorème CAP en ajoutant le compromis entre cohérence et latence, même en l'absence de toute partition réseau.
2. Les tests de chaos engineering (comme Chaos Monkey chez Netflix), qui appliquent une démarche similaire à celle de Jepsen — provoquer délibérément des pannes pour vérifier que le système réagit réellement comme prévu — mais à l'échelle de toute une infrastructure plutôt qu'à une seule base de données.
3. La cohérence éventuelle (eventual consistency) et ses variantes intermédiaires (cohérence causale, read-your-writes), des modèles de cohérence plus nuancés que le simple choix binaire entre cohérence forte et disponibilité maximale.

## Mini-projet
Choisis une base de données distribuée que tu utilises ou connais (MongoDB, Cassandra, DynamoDB, CockroachDB...) et cherche dans sa documentation officielle comment elle se positionne elle-même sur l'axe CP/AP. Puis cherche, sur jepsen.io/analyses, si un rapport Jepsen existe pour cette base de données : si oui, résume en quelques phrases l'écart éventuel constaté entre les garanties annoncées officiellement et le comportement réellement observé par les tests Jepsen.

## Ma synthèse


---
- [ ] 💛 Favori
