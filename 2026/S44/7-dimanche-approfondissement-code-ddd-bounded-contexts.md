# Approfondissement : Le Domain-Driven Design et les Bounded Contexts

> Dimanche 1 novembre 2026 · Approfondissement · Semaine 44
> Fiche source : [6-samedi-architecture-ddd-bounded-contexts.md](6-samedi-architecture-ddd-bounded-contexts.md)

## Pourquoi ce sujet cette semaine
Aucune case ⭐ n'a été cochée sur les six fiches de code de la semaine 44 (traits Rust, fzf, asdf, Liskov Substitution Principle, pattern Command, DDD/Bounded Contexts). J'ai donc sélectionné moi-même le sujet le plus riche à creuser. Les Bounded Contexts sont le concept le plus structurant des six : contrairement à un outil (fzf, asdf) ou un patron ponctuel (Command), le DDD touche à la manière même d'organiser un système entier autour du métier, avec une littérature de référence abondante et des études de cas réelles documentées — un terrain idéal pour aller vraiment loin.

## Rappel express
- Le Bounded Context est une frontière explicite à l'intérieur de laquelle un modèle métier et son vocabulaire (le langage omniprésent) restent cohérents, sans chercher à imposer un modèle unique universel à tout le système.
- Le même terme métier (« Commande », « Client ») peut légitimement avoir des représentations différentes selon le contexte borné où il est utilisé, chacune valide dans son périmètre.
- Des mécanismes explicites de traduction (Context Mapping) sont nécessaires lorsque deux contextes bornés doivent communiquer entre eux.

## Plan d'exploration
1. **Revenir à la source** : relire le chapitre sur les Bounded Contexts dans *Domain-Driven Design* d'Eric Evans (2003), en particulier les relations entre contextes (Shared Kernel, Anticorruption Layer, Context Map) — le texte qui a défini le vocabulaire encore utilisé aujourd'hui.
2. **Revoir la conférence avec ce cadre en tête** : réécouter la conférence d'Eric Evans à DDD Europe 2020 sur les Bounded Contexts, cette fois en repérant explicitement les exemples de patterns stratégiques qu'il mentionne.
3. **Confronter la théorie à la pratique** : relire l'article de Milan Jovanovic sur les Bounded Contexts en gardant en tête l'exemple du mini-exercice de la fiche source (le terme « Commande » dans un e-commerce), et essayer de repérer un découpage similaire dans un projet réel que tu connais.

## Pour aller vraiment loin
- 📖 Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2003 — le livre fondateur (560 p.), avec un chapitre entier consacré aux relations entre Bounded Contexts.
- 📖 Vaughn Vernon, *Domain-Driven Design Distilled*, Addison-Wesley, 2016 (176 p.) — version courte et pratique, idéale pour appliquer rapidement le Context Mapping et les patterns stratégiques sans lire les 560 pages d'Evans.
- 📰 [Bounded Contexts in the Wikimedia Fundraising software](https://www.entropywins.wtf/blog/2018/08/14/bounded-contexts-in-the-wikimedia-fundraising-software/) — Jeroen De Dauw, ~15 min de lecture — étude de cas réelle et documentée (avec dépôts GitHub publics `wmde/fundraising-*`) de découpage en Bounded Contexts et Clean Architecture dans le système de collecte de dons de Wikimedia Allemagne.

## Sujets voisins
1. Le Context Mapping et les patterns stratégiques du DDD (Shared Kernel, Anticorruption Layer, Open Host Service) pour formaliser les relations entre contextes.
2. L'Event Storming (Alberto Brandolini), une technique d'atelier collaboratif pour découvrir les Bounded Contexts d'un domaine avec les experts métier.
3. La relation entre DDD et microservices : pourquoi un bon découpage en Bounded Contexts précède presque toujours un bon découpage en microservices, et pas l'inverse.

## Mini-projet
Prends un domaine métier que tu connais (ou invente une boutique en ligne simple) et identifie au moins deux Bounded Contexts distincts pour un même terme central (par exemple « Produit » dans un contexte « Catalogue » vs. un contexte « Stock »). Pour chacun, écris un petit modèle de données en pseudo-code listant uniquement les attributs pertinents dans ce contexte précis. Puis écris la définition d'un mécanisme de traduction minimal (une fonction ou un petit mapping) qui permettrait à ces deux contextes de s'échanger l'information essentielle sans partager leur modèle complet.

## Ma synthèse


---
- [ ] 💛 Favori
