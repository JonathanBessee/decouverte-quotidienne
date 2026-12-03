# Le principe d'information hiding de David Parnas

> Jeudi 3 décembre 2026 · Conception orientée objet · Semaine 49

## En 5 lignes
En 1972, l'informaticien David Parnas publie l'article fondateur « On the Criteria To Be Used in Decomposing Systems into Modules », dans lequel il s'attaque à une idée reçue de l'époque : découper un système en modules selon les étapes d'un algorithme (d'abord ceci, puis cela). Il propose à la place un critère radicalement différent : chaque module doit être conçu autour d'une décision susceptible de changer (un format de fichier, un algorithme de tri, une structure de données), et cacher cette décision derrière une interface stable que les autres modules utilisent sans jamais connaître le détail interne. C'est le principe d'« information hiding » : ce n'est pas tant la donnée elle-même qu'on protège, mais la décision de conception qui pourrait évoluer. En programmation orientée objet moderne, ce principe se retrouve sous le nom d'encapsulation, même si Parnas lui-même et certains auteurs distinguent les deux : l'encapsulation regroupe des données et des comportements dans une même unité, tandis que l'information hiding est l'intention plus large de cacher ce qui est volatile pour limiter l'impact d'un changement futur.

## Pourquoi c'est utile
Appliquer ce principe, c'est se demander systématiquement « qu'est-ce qui est susceptible de changer ici ? » avant de découper son code en classes ou modules : si demain tu remplaces ta base de données, ton algorithme de calcul de prix, ou ton format de sérialisation, seul le module qui cache cette décision devrait avoir besoin d'être modifié — le reste du programme, qui ne dépend que de l'interface stable, continue de fonctionner sans y toucher.

## Ressources
- 🎬 [Intro to Object Oriented Programming – Crash Course](https://www.youtube.com/watch?v=SiBw7os-_zI) — freeCodeCamp.org (EN), ~30 min
- 📰 [Information Hiding vs. Encapsulation in Java](https://www.baeldung.com/java-information-hiding-vs-encapsulation) — Baeldung (EN), ~7 min de lecture
- 🔗 [On the Criteria To Be Used in Decomposing Systems into Modules](https://www.cse.sc.edu/~mgv/csce590f20/ParnasCriteria.pdf) — David L. Parnas, *Communications of the ACM*, 1972 (EN), ~20 min de lecture

## Exemple ou mini-exercice
Compare deux découpages pour calculer une remise sur un panier d'achat :
```python
# Mauvais découpage : la décision "comment calculer la remise" fuit partout
def prix_final(panier, type_client):
    if type_client == "premium":
        return panier.total * 0.9
    elif type_client == "standard":
        return panier.total * 0.95
    return panier.total

# Bon découpage : la décision est cachée derrière une interface stable
class CalculateurRemise:
    def appliquer(self, total, type_client):
        taux = {"premium": 0.9, "standard": 0.95}.get(type_client, 1.0)
        return total * taux

def prix_final(panier, type_client):
    return CalculateurRemise().appliquer(panier.total, type_client)
```
Demain, si les taux de remise doivent venir d'une base de données plutôt que d'être codés en dur, seule la classe `CalculateurRemise` doit changer — `prix_final` n'a aucune idée de comment la remise est calculée, et n'a donc rien à modifier.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
