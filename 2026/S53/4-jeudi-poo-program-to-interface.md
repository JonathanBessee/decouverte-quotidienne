# Programmer pour une interface, pas pour une implémentation

> Jeudi 31 décembre 2026 · Conception orientée objet · Semaine 53

## En 5 lignes
« Program to an interface, not an implementation » (programmer pour une interface, pas pour une implémentation) est l'un des deux principes fondateurs mis en avant dans le livre fondateur *Design Patterns: Elements of Reusable Object-Oriented Software* du Gang of Four (1994), aux côtés de « favoriser la composition à l'héritage » déjà traité dans ce carnet. L'idée consiste à faire dépendre son code d'un type abstrait (une interface, ou une classe abstraite) qui décrit un comportement attendu, plutôt que de dépendre directement d'une classe concrète précise qui l'implémente. Tant que le code appelant ne connaît que l'interface, l'implémentation concrète utilisée en coulisses peut être remplacée à tout moment par une autre, pourvu qu'elle respecte le même contrat, sans qu'une seule ligne du code appelant n'ait besoin d'être modifiée. Ce principe est au cœur de nombreux design patterns du GoF, le pattern Strategy en étant l'exemple le plus canonique : le code qui utilise une stratégie ne connaît que l'interface commune à toutes les stratégies possibles, jamais la logique interne de celle qui est effectivement choisie.

## Pourquoi c'est utile
Dépendre directement d'une classe concrète crée un couplage fort qui rend tout changement d'implémentation coûteux, puisqu'il faut alors modifier chaque endroit du code qui référence cette classe précise ; en dépendant uniquement d'une interface, on peut changer librement l'implémentation sous-jacente — passer d'un fournisseur de paiement à un autre, d'un système de stockage local à un stockage cloud — sans jamais toucher au code qui orchestre ce comportement.

## Ressources
- 🎬 [Strategy Pattern – Design Patterns (ep 1)](https://www.youtube.com/watch?v=v9ejT8FO-7I) — Christopher Okhravi (EN), ~18 min
- 📰 [Design Principles from Design Patterns](https://www.artima.com/articles/design-principles-from-design-patterns) — entretien avec Erich Gamma, Bill Venners, Artima.com (EN), ~11 min de lecture
- 🔗 [Program to an Interface, Not an Implementation](https://www.baeldung.com/cs/program-to-interface) — Baeldung (EN), ~8 min de lecture

## Exemple ou mini-exercice
Compare un code couplé à une implémentation concrète et sa version découplée via une interface :
```python
# Couplé à une implémentation concrète
class ServiceEmail:
    def envoyer(self, message):
        print(f"Envoi par email : {message}")

class Notificateur:
    def __init__(self):
        self.service = ServiceEmail()  # dépendance directe à une classe concrète

    def notifier(self, message):
        self.service.envoyer(message)

# Programmé pour une interface
from abc import ABC, abstractmethod

class ServiceNotification(ABC):
    @abstractmethod
    def envoyer(self, message): ...

class ServiceEmail(ServiceNotification):
    def envoyer(self, message):
        print(f"Envoi par email : {message}")

class ServiceSMS(ServiceNotification):
    def envoyer(self, message):
        print(f"Envoi par SMS : {message}")

class Notificateur:
    def __init__(self, service: ServiceNotification):
        self.service = service  # dépendance à l'interface, pas à une implémentation précise

    def notifier(self, message):
        self.service.envoyer(message)

notificateur = Notificateur(ServiceSMS())  # change d'implémentation sans toucher à Notificateur
notificateur.notifier("Votre commande est prête")
```
Essaie d'ajouter un troisième service, `ServiceNotificationPush`, sans modifier une seule ligne de la classe `Notificateur` : seule l'instanciation (`Notificateur(ServiceNotificationPush())`) change.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
