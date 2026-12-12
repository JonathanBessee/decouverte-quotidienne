# Le pattern Anti-Corruption Layer

> Samedi 12 décembre 2026 · Architecture logicielle · Semaine 50

## En 5 lignes
L'Anti-Corruption Layer (ACL, couche anti-corruption) est un concept issu du Domain-Driven Design d'Eric Evans, conçu pour protéger le modèle de domaine propre et cohérent d'un nouveau système lorsqu'il doit interagir avec un système legacy dont le modèle est mal structuré, incohérent, ou simplement conçu selon des concepts très différents. Plutôt que de laisser les structures de données et le vocabulaire du système legacy s'infiltrer directement dans le nouveau code, l'ACL introduit une couche de traduction dédiée, placée à la frontière entre les deux systèmes, qui convertit dans les deux sens les concepts de l'un vers les concepts de l'autre. Le nouveau système ne parle ainsi jamais directement au système legacy : il parle uniquement à sa propre couche anti-corruption, qui porte seule la responsabilité de comprendre et de traduire les bizarreries du système externe.

## Pourquoi c'est utile
Sans cette couche de protection, les concepts bancals ou obsolètes d'un système legacy ont tendance à se répandre insidieusement dans tout le nouveau code qui l'intègre, un peu comme une fuite qui contaminerait progressivement un modèle de domaine par ailleurs propre et bien pensé ; en isolant cette traduction dans une seule couche dédiée, le reste du nouveau système reste cohérent, et le jour où le système legacy est finalement remplacé ou mis à jour, seule cette couche de traduction a besoin d'être modifiée.

## Ressources
- 🎬 [DDD and Microservices: At Last, Some Boundaries!](https://www.infoq.com/presentations/ddd-microservices-2016/) — Eric Evans, InfoQ (EN), ~53 min (inscription gratuite possiblement requise sur InfoQ)
- 📰 [Anti-corruption Layer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer) — Microsoft Azure Architecture Center (EN), ~7 min de lecture
- 🔗 [Anti-Corruption Layer For Mapping Between Boundaries](https://codeopinion.com/anti-corruption-layer-for-mapping-between-boundaries/) — Derek Comartin, CodeOpinion (EN), ~8 min de lecture

## Exemple ou mini-exercice
Un système de commandes moderne qui doit s'intégrer à un ancien système de stock legacy aux conventions obscures :
```python
# Modèle legacy, avec des champs mal nommés et des codes numériques opaques
# {"itm_cd": "A4512", "qty_avl": 37, "stat_flg": 2}

class CoucheAntiCorruption:
    STATUTS_LEGACY = {1: "en_rupture", 2: "disponible", 3: "en_commande"}

    def vers_modele_domaine(self, donnee_legacy: dict) -> "ArticleStock":
        return ArticleStock(
            reference=donnee_legacy["itm_cd"],
            quantite_disponible=donnee_legacy["qty_avl"],
            statut=self.STATUTS_LEGACY[donnee_legacy["stat_flg"]],
        )

class ArticleStock:
    def __init__(self, reference: str, quantite_disponible: int, statut: str):
        self.reference = reference
        self.quantite_disponible = quantite_disponible
        self.statut = statut

# Le reste du nouveau système ne voit jamais "itm_cd", "qty_avl" ou "stat_flg" :
# il manipule uniquement des objets ArticleStock propres et explicites.
```
Essaie d'imaginer ce qui se passerait si, demain, le système legacy changeait son codage de statuts (`stat_flg`) : identifie précisément quelle partie du code aurait besoin d'être modifiée dans cette architecture, et compare avec ce qui se passerait si ces codes legacy étaient dispersés directement partout dans le nouveau système.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
