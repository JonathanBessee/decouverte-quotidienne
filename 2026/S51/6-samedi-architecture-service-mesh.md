# Le Service Mesh

> Samedi 19 décembre 2026 · Architecture logicielle · Semaine 51

## En 5 lignes
Dans une architecture à microservices, chaque service doit gérer une quantité importante de logique réseau transverse qui n'a rien à voir avec sa logique métier propre : chiffrement TLS mutuel entre services, nouvelles tentatives (retries) en cas d'échec, limitation de débit, routage avancé, et observabilité détaillée des appels. Un Service Mesh (maillage de services) déplace toute cette logique hors du code applicatif, en la confiant à un proxy léger (le plus souvent basé sur Envoy) déployé en « sidecar » à côté de chaque instance de service. Tous les appels réseau entrants et sortants d'un service transitent par son propre sidecar, qui applique les règles définies de façon centralisée par un plan de contrôle (control plane), lui-même configuré indépendamment du code des services. Les deux implémentations les plus répandues de ce modèle sont Istio (avec son control plane Istiod) et Linkerd (avec son propre proxy écrit en Rust, plus léger qu'Envoy).

## Pourquoi c'est utile
Sans Service Mesh, implémenter correctement le chiffrement, les retries ou l'observabilité oblige soit à dupliquer cette logique dans chaque service (souvent dans des langages différents), soit à l'intégrer via une bibliothèque partagée qui couple tous les services à une même technologie ; en confiant cette responsabilité à des sidecars transparents, les équipes qui développent les services n'ont plus besoin d'implémenter eux-mêmes cette logique réseau, et les règles de sécurité ou de résilience peuvent être modifiées de façon centralisée sans toucher au code d'un seul service.

## Ressources
- 🎬 [The Great Sidecar Debate](https://www.buoyant.io/media/the-great-sidecar-debate) — William Morgan (créateur de Linkerd), KubeCon + CloudNativeCon Europe 2025 (EN), ~30 min
- 📰 [What is Istio?](https://istio.io/latest/docs/overview/what-is-istio/) — documentation officielle Istio (EN), ~9 min de lecture
- 🔗 [Architecture](https://linkerd.io/2/reference/architecture/) — documentation officielle Linkerd (EN), ~7 min de lecture

## Exemple ou mini-exercice
Sans Service Mesh, chaque service doit implémenter lui-même sa logique de résilience :
```yaml
# Avec un Service Mesh (Istio), la règle de retry se définit
# une seule fois, en dehors du code de chaque service :
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: service-facturation
spec:
  hosts:
    - service-facturation
  http:
    - retries:
        attempts: 3
        perTryTimeout: 2s
      route:
        - destination:
            host: service-facturation
```
Aucun code applicatif n'a besoin de connaître cette règle : le sidecar Envoy déployé à côté de chaque appelant de `service-facturation` applique automatiquement jusqu'à 3 tentatives avec un délai de 2 secondes chacune. Essaie d'imaginer combien de services devraient être modifiés individuellement pour appliquer la même règle de retry sans Service Mesh, si cette logique était codée en dur dans chacun d'eux.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
