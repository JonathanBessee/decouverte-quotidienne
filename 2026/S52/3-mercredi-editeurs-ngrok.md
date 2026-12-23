# ngrok, exposer son serveur local sur Internet

> Mercredi 23 décembre 2026 · Éditeurs & environnements de dev · Semaine 52

## En 5 lignes
ngrok crée un tunnel sécurisé entre une URL publique accessible depuis Internet et un serveur qui tourne en local sur la machine d'un développeur, par exemple un serveur de développement lancé sur `localhost:3000`. Concrètement, l'outil lance un agent en ligne de commande qui établit une connexion sortante vers l'infrastructure de ngrok, laquelle attribue une URL publique temporaire (ou persistante selon l'offre) qui redirige tout le trafic entrant vers le port local choisi — sans configuration réseau complexe côté routeur ou pare-feu, et sans avoir besoin de déployer son code sur un vrai serveur. L'agent affiche aussi en temps réel le détail des requêtes reçues, ce qui permet d'inspecter et de rejouer facilement le trafic HTTP pendant le débogage.

## Pourquoi c'est utile
Tester un webhook envoyé par un service tiers (un fournisseur de paiement, une plateforme de messagerie) nécessite normalement une URL publique joignable depuis Internet, ce qu'un simple `localhost` ne permet pas ; avec ngrok, on peut recevoir ces webhooks directement sur sa machine de développement en quelques secondes, ou partager une démo temporaire avec un client sans configurer le moindre hébergement — un gain de temps important dans les phases de développement et de débogage d'intégrations externes.

## Ressources
- 📰 [Getting Started](https://ngrok.com/docs/getting-started/) — documentation officielle ngrok (EN), ~10 min de lecture
- 📰 [Ngrok - Créer un tunnel pour vos applications locales](https://korben.info/ngrok-creer-un-tunnel-pour-vos-applications-locale.html) — Korben.info, ~9 min de lecture
- 🔗 [Tester avec Ngrok](https://developer.vonage.com/fr/getting-started/tools/ngrok) — Vonage Developer, ~6 min de lecture

## Exemple ou mini-exercice
Expose un serveur de développement local en une seule commande :
```bash
# Ton serveur tourne déjà en local, par exemple sur le port 3000
npm run dev  # démarre un serveur sur http://localhost:3000

# Dans un autre terminal, après avoir configuré ton token d'authentification
ngrok config add-authtoken <ton_token>
ngrok http 3000
```
ngrok affiche alors une URL publique du type `https://a1b2c3d4.ngrok-free.app`, qui redirige automatiquement tout le trafic reçu vers ton serveur local sur le port 3000. Essaie d'envoyer une requête à cette URL publique depuis un autre appareil (ton téléphone, par exemple) et observe, dans le terminal où tourne ngrok, le détail de la requête affichée en temps réel.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
