# Approfondissement : l'architecture hexagonale (ports & adapters)

> Dimanche 20 septembre 2026 · Approfondissement (code) · Semaine 38
> Fiche d'origine : [L'architecture hexagonale (ports & adapters)](6-samedi-architecture-hexagonale.md)

*Aucune fiche code de la semaine n'avait été cochée ⭐ — j'ai choisi de creuser l'architecture hexagonale parce que c'est le sujet le plus riche et le plus transversal de la semaine : il donne un cadre concret à la composition (jeudi) et au pattern Strategy (vendredi), qui en sont tous deux des briques naturelles.*

## Rappel express
L'architecture hexagonale (Alistair Cockburn, 2005) isole le cœur métier de l'application derrière des interfaces (les ports), que des implémentations concrètes (les adapters) viennent brancher à l'infrastructure réelle. Le principe central est l'inversion de dépendance : c'est toujours l'infrastructure qui dépend du domaine, jamais l'inverse. Résultat, le domaine se teste sans base de données ni serveur, et chaque brique d'infrastructure se remplace sans toucher à la logique métier.

## Plan d'exploration

### 1. Le fondement théorique : le principe d'inversion de dépendance
L'architecture hexagonale n'est au fond qu'une mise en pratique systématique du « D » de SOLID : les modules de haut niveau (le domaine) ne doivent pas dépendre des modules de bas niveau (la base de données, le framework web) — les deux doivent dépendre d'abstractions. Comprendre ce principe isolément, avant même de parler d'hexagone, aide à voir que l'architecture hexagonale est une conséquence logique plutôt qu'une recette arbitraire.
- **Notions clés** : inversion de dépendance, abstraction vs implémentation, couplage, module de haut niveau / bas niveau.
- **Ressource** : [Inversion des dépendances](https://fr.wikipedia.org/wiki/Inversion_des_d%C3%A9pendances) — Wikipédia FR, ~8 min.

### 2. Ports primaires vs ports secondaires : structurer un vrai projet
En pratique, tous les ports ne se ressemblent pas : les ports primaires (driving) exposent les cas d'usage de l'application vers l'extérieur (ce qu'une API REST ou une CLI vient appeler), tandis que les ports secondaires (driven) déclarent ce dont le domaine a besoin de l'extérieur (persistance, envoi d'email, appel à un service tiers). Cette distinction guide directement l'organisation des dossiers d'un projet réel (domain / application / infrastructure).
- **Notions clés** : port primaire (driving), port secondaire (driven), adapter primaire, adapter secondaire.
- **Ressource** : [L'architecture hexagonale en 5 min](https://cdiese.fr/larchitecture-hexagonale-en-5-min/) — CDiese, ~5 min.

### 3. La famille des architectures « oignon » : Clean Architecture et Onion Architecture
L'architecture hexagonale n'est pas isolée : la Clean Architecture de Robert C. Martin (2012) et l'Onion Architecture de Jeffrey Palermo reposent sur la même idée centrale — repousser les détails d'infrastructure en périphérie — avec un vocabulaire et des cercles concentriques différents. Savoir les distinguer évite de se perdre quand un article ou un collègue emploie l'un des trois termes pour désigner, au fond, la même famille de solutions.
- **Notions clés** : Clean Architecture, Onion Architecture, cercles concentriques, use cases / entities.
- **Ressource** : [Hexagonal Architecture x Onion Architecture x Clean Architecture: their differences](https://www.buarki.com/blog/onion-cleanarch-hexagonal) — buarki.com (EN), ~10 min.

## Pour aller vraiment loin
- 🎤 [La fin des architectures en couches avec l'approche hexagonale](https://www.youtube.com/watch?v=p029gSnlnfU) — Benjamin Legros, conférence Devoxx (FR), ~45 min
- 📖 *Clean Architecture: A Craftsman's Guide to Software Structure and Design* — Robert C. Martin (EN), le livre de référence sur toute cette famille d'architectures
- 💻 [devoxx-lab-architecture-hexagonale](https://github.com/jycr/devoxx-lab-architecture-hexagonale) — dépôt GitHub, lab pratique pour s'exercer étape par étape

## Sujets voisins
1. Le Domain-Driven Design (DDD), souvent associé à l'architecture hexagonale pour modéliser le domaine lui-même
2. Le pattern CQRS (séparer les chemins de lecture et d'écriture)
3. Les tests d'architecture automatisés (ArchUnit, dependency-cruiser) pour vérifier dans la durée que personne n'a réintroduit une dépendance interdite

## Mini-projet
Construis une petite application de gestion de bibliothèque (emprunter / rendre un livre) selon ces règles : le domaine (règles métier : un livre déjà emprunté ne peut pas l'être à nouveau) ne doit importer aucune bibliothèque externe ; commence par un adapter de persistance « en mémoire » (une simple liste), fais fonctionner toute l'application avec, puis remplace-le par un adapter fichier JSON ou base de données réelle — sans changer une seule ligne du domaine ni des cas d'usage.

## Ma synthèse

---
- [ ] 💛 Favori

