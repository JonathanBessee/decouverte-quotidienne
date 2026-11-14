# Le pattern Sidecar

> Samedi 14 novembre 2026 · Architecture logicielle · Semaine 46

## En 5 lignes
Dans une architecture de microservices, le pattern Sidecar consiste à déployer, à côté de chaque service applicatif — dans le même pod Kubernetes, par exemple —, un second conteneur dédié à des préoccupations transverses : observabilité, chiffrement TLS, journalisation, nouvelles tentatives en cas d'échec (retry), découverte de services. Ce conteneur « side-car » intercepte le trafic réseau entrant et sortant du service principal pour y ajouter ces fonctionnalités de façon totalement transparente, sans jamais modifier le code de l'application elle-même. C'est le principe fondateur des service mesh modernes comme Istio ou Linkerd : un proxy sidecar (très souvent Envoy) est déployé automatiquement à côté de chaque service du système, formant un réseau de proxys qui gère uniformément tout le trafic inter-services, indépendamment du langage ou du framework dans lequel chaque service est écrit.

## Pourquoi c'est utile
Dès que tu dois ajouter une préoccupation transverse (chiffrement, retries automatiques, métriques détaillées) à des dizaines de microservices écrits dans des langages différents, le pattern Sidecar t'évite de réimplémenter cette logique dans chaque service : tu la centralises une seule fois dans le proxy sidecar, déployé uniformément à côté de chaque service, qui bénéficie alors de la fonctionnalité sans qu'une seule ligne de son propre code n'ait eu besoin de changer.

## Ressources
- 🎬 [Istio Service Mesh: Core Concepts](https://www.youtube.com/watch?v=6zDrLvpfCK4) — IBM Cloud, Ram Vennam (EN), ~5 min
- 📰 [Pattern: Sidecar](https://microservices.io/patterns/deployment/sidecar.html) — microservices.io, Chris Richardson (EN), ~8 min de lecture
- 🔗 [Sidecar pattern](https://learn.microsoft.com/azure/architecture/patterns/sidecar) vs [Ambassador pattern](https://learn.microsoft.com/azure/architecture/patterns/ambassador) — Azure Architecture Center, Microsoft Learn (EN), ~12 min de lecture pour les deux

## Exemple ou mini-exercice
Illustre le principe avec un manifeste Kubernetes minimaliste déployant un conteneur applicatif et son sidecar dans le même pod :
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mon-service-avec-sidecar
spec:
  containers:
    - name: application-principale
      image: mon-service:1.0
      ports:
        - containerPort: 8080

    - name: proxy-sidecar
      image: envoyproxy/envoy:v1.28
      ports:
        - containerPort: 9901   # port d'administration/métriques du proxy
```
Les deux conteneurs partagent le même réseau et le même cycle de vie au sein du pod. Réfléchis à ce qui se passerait si tu voulais ajouter du chiffrement TLS entre services sans sidecar (en modifiant chaque application) comparé à l'approche sidecar (en configurant uniquement le proxy) — puis cherche dans quel cas le pattern Ambassador, qui ne gère que le trafic sortant vers un service externe spécifique, serait plus adapté qu'un sidecar généraliste comme celui-ci.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
