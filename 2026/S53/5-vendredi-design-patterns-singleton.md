# Le pattern Singleton

> Vendredi 1 janvier 2027 · Design Patterns · Semaine 53

## En 5 lignes
Le pattern Singleton garantit qu'une classe ne peut avoir qu'une seule instance dans toute l'application, et fournit un point d'accès global à cette instance unique — souvent utilisé pour des ressources partagées comme une configuration globale ou une connexion à une base de données, qu'il semblerait absurde de dupliquer. C'est aussi devenu l'un des patterns les plus controversés du Gang of Four : de nombreux développeurs le considèrent aujourd'hui comme un anti-pattern en pratique, car il introduit un état global caché dans le code, accessible de n'importe où sans qu'aucune signature de fonction ne le révèle explicitement. Ce couplage caché rend les tests unitaires nettement plus difficiles : impossible de substituer facilement l'instance unique par une version factice (un mock) pour isoler un test, et l'ordre d'exécution des tests peut lui-même influencer leurs résultats si l'un d'eux modifie l'état interne du singleton avant qu'un autre ne s'exécute.

## Pourquoi c'est utile
Comprendre cette controverse évite de recourir au Singleton par réflexe dès qu'une ressource doit exister en un seul exemplaire : dans la grande majorité des cas, il est préférable de créer une seule instance explicitement au démarrage de l'application, puis de la transmettre (injection de dépendance) à chaque composant qui en a besoin, plutôt que de la rendre accessible globalement — ce qui conserve l'avantage d'une instance unique tout en gardant le code testable et les dépendances de chaque composant clairement visibles.

## Ressources
- 🎬 [The Clean Code Talks - "Global State and Singletons"](https://www.youtube.com/watch?v=-FRm3VPhseI) — Misko Hevery, Google Tech Talks (EN), ~54 min
- 📰 [Singleton](https://refactoring.guru/design-patterns/singleton) — Refactoring Guru (EN), ~10 min de lecture
- 🔗 [Singleton Pattern and Its Issues in Java](https://www.baeldung.com/java-patterns-singleton-cons) — Baeldung (EN), ~10 min de lecture

## Exemple ou mini-exercice
Compare un Singleton classique et son équivalent avec injection de dépendance explicite :
```python
# Singleton classique : état global caché, difficile à tester isolément
class ConfigurationGlobale:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.valeurs = {}
        return cls._instance

class ServiceEmail:
    def envoyer(self, message):
        config = ConfigurationGlobale()  # dépendance cachée, invisible dans la signature
        print(f"Envoi via {config.valeurs.get('serveur_smtp')} : {message}")

# Avec injection de dépendance : une seule instance créée explicitement,
# mais la dépendance reste visible et substituable dans les tests
class Configuration:
    def __init__(self, valeurs: dict):
        self.valeurs = valeurs

class ServiceEmail:
    def __init__(self, config: Configuration):  # dépendance explicite
        self.config = config

    def envoyer(self, message):
        print(f"Envoi via {self.config.valeurs.get('serveur_smtp')} : {message}")

config = Configuration({"serveur_smtp": "smtp.exemple.com"})
service = ServiceEmail(config)
```
Essaie d'écrire un test unitaire pour `ServiceEmail.envoyer` dans chacune des deux versions : observe à quel point il est plus simple, dans la seconde version, de passer une configuration factice sans dépendre d'un état global partagé par tous les autres tests.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
