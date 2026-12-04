# Le pattern Chain of Responsibility

> Vendredi 4 décembre 2026 · Design Patterns · Semaine 49

## En 5 lignes
Le pattern Chain of Responsibility (chaîne de responsabilité) organise une série de gestionnaires (handlers) les uns après les autres, chacun recevant une requête et décidant soit de la traiter lui-même, soit de la transmettre au suivant dans la chaîne. L'émetteur de la requête ne connaît que le premier maillon de la chaîne : il n'a besoin de savoir ni combien de gestionnaires existent, ni lequel finira par traiter la demande. C'est exactement le principe des middlewares HTTP (authentification, puis logging, puis validation, chacun pouvant arrêter la chaîne ou laisser passer la requête au suivant), ou de la propagation des événements dans une interface graphique (un clic remonte du composant le plus précis vers ses parents jusqu'à ce qu'un gestionnaire le prenne en charge). Ce découpage évite un unique bloc de code truffé de `if/elif` géants qui devrait connaître toutes les règles de traitement possibles en un seul endroit.

## Pourquoi c'est utile
Dès que plusieurs règles ou étapes de traitement doivent s'appliquer à une même requête dans un ordre précis, sans que l'appelant ait besoin de connaître cet ordre ni ces règles à l'avance, ce pattern permet d'ajouter, retirer ou réordonner des gestionnaires indépendamment les uns des autres — typiquement pour une pile de validations successives, un système de permissions à plusieurs niveaux, ou un pipeline de traitement de logs.

## Ressources
- 📰 [Chain of Responsibility](https://refactoring.guru/design-patterns/chain-of-responsibility) — Refactoring Guru, Alexander Shvets (EN), ~12 min de lecture
- 🎬 [Break the Chain Asynchronously](https://particular.net/videos/break-the-chain-asynchronously) — Daniel Marbach, Particular Software (EN), ~35 min
- 🔗 [chain-of-responsibility](https://github.com/iluwatar/java-design-patterns/tree/master/chain-of-responsibility) — dépôt java-design-patterns, iluwatar (EN), ~15 min de lecture

## Exemple ou mini-exercice
Une chaîne de validation d'un formulaire d'inscription, où chaque validateur transmet au suivant si tout va bien :
```python
class Validateur:
    def __init__(self, suivant=None):
        self.suivant = suivant

    def valider(self, donnees):
        if self.suivant:
            return self.suivant.valider(donnees)
        return True

class ValidateurEmail(Validateur):
    def valider(self, donnees):
        if "@" not in donnees.get("email", ""):
            raise ValueError("Email invalide")
        return super().valider(donnees)

class ValidateurMotDePasse(Validateur):
    def valider(self, donnees):
        if len(donnees.get("mot_de_passe", "")) < 8:
            raise ValueError("Mot de passe trop court")
        return super().valider(donnees)

chaine = ValidateurEmail(ValidateurMotDePasse())
chaine.valider({"email": "a@b.com", "mot_de_passe": "12345678"})  # passe
```
Essaie d'ajouter un troisième validateur (par exemple `ValidateurAge`) sans toucher au code des deux premiers : il te suffit de l'insérer dans la chaîne au bon endroit.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
