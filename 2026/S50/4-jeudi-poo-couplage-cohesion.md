# Le couplage et la cohésion en conception logicielle

> Jeudi 10 décembre 2026 · Conception orientée objet · Semaine 50

## En 5 lignes
Le couplage mesure à quel point les modules ou classes d'un système dépendent les uns des autres : un couplage fort signifie que modifier une classe en oblige souvent à modifier plusieurs autres, parce qu'elles sont étroitement imbriquées (elles connaissent les détails internes les unes des autres, partagent des structures de données mutables, ou s'appellent directement en chaîne). La cohésion, de son côté, mesure à quel point les responsabilités regroupées à l'intérieur d'une même classe sont réellement liées entre elles par un objectif commun : une classe à forte cohésion ne fait qu'une seule chose claire, tandis qu'une classe à faible cohésion regroupe des responsabilités disparates qui n'ont pas vraiment de raison d'être ensemble. L'objectif recherché en conception logicielle est presque toujours la combinaison d'un couplage faible (les modules restent largement indépendants les uns des autres) et d'une cohésion forte (chaque module reste concentré sur une responsabilité unique et bien définie) — les deux axes se renforcent généralement l'un l'autre : une classe très cohésive a naturellement moins de raisons d'être couplée à de nombreuses autres classes.

## Pourquoi c'est utile
Un système à fort couplage et faible cohésion devient fragile et coûteux à faire évoluer : un changement apparemment anodin dans une classe se propage en cascade et casse du code apparemment sans lien, ce qui rend chaque modification risquée et ralentit toute l'équipe ; à l'inverse, un couplage faible et une cohésion forte permettent de modifier, tester et remplacer un module isolément, sans craindre d'effets de bord ailleurs dans le système.

## Ressources
- 🎬 [Coupling Is The Biggest Challenge In Software Engineering](https://www.youtube.com/watch?v=plMttQWztRM) — Dave Farley, Continuous Delivery (EN), ~14 min
- 📰 [Cohesion vs Coupling](https://www.baeldung.com/cs/cohesion-vs-coupling) — Baeldung on Computer Science (EN), ~6 min de lecture
- 🔗 [Coupling and Cohesion – Software Engineering](https://www.geeksforgeeks.org/software-engineering/coupling-and-cohesion-software-engineering/) — GeeksforGeeks (EN), ~9 min de lecture

## Exemple ou mini-exercice
Compare deux versions d'une classe `GestionCommande`, l'une à faible cohésion et fort couplage, l'autre corrigée :
```python
# Faible cohésion : cette classe fait beaucoup de choses sans rapport direct
class GestionCommande:
    def calculer_total(self, commande): ...
    def envoyer_email_confirmation(self, commande): ...
    def generer_facture_pdf(self, commande): ...
    def enregistrer_log_audit(self, commande): ...

# Cohésion forte : chaque classe a une seule responsabilité claire
class CalculateurTotal:
    def calculer(self, commande): ...

class NotificateurEmail:
    def envoyer_confirmation(self, commande): ...

class GenerateurFacture:
    def generer_pdf(self, commande): ...

class JournalAudit:
    def enregistrer(self, commande): ...
```
Dans la seconde version, modifier la façon de générer les factures PDF ne touche plus qu'à `GenerateurFacture`, sans risquer de casser l'envoi d'e-mails ou le calcul du total — identifie, dans un code que tu maintiens, une classe qui mélangerait plusieurs responsabilités sans rapport direct entre elles.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
