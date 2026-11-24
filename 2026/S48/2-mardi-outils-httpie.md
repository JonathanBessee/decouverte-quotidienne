# HTTPie, un client HTTP plus lisible que curl

> Mardi 24 novembre 2026 · Outils · Semaine 48

## En 5 lignes
HTTPie (prononcé « aitch-tee-tee-pie ») est un client HTTP en ligne de commande conçu pour être nettement plus intuitif et lisible que `curl`. Là où `curl` demande une syntaxe assez verbeuse pour construire une requête avec des en-têtes et un corps JSON, HTTPie simplifie radicalement l'écriture : `http POST api.exemple.com nom=Jean age:=30` envoie directement une requête POST avec un corps JSON `{"nom": "Jean", "age": 30}`, sans avoir besoin d'écrire explicitement `-H "Content-Type: application/json"` ni d'échapper des guillemets. Sa sortie est elle aussi pensée pour la lisibilité : coloration syntaxique automatique des réponses JSON, séparation visuelle claire entre en-têtes et corps de réponse, et mise en forme automatique qui rend immédiatement lisible une réponse d'API même complexe.

## Pourquoi c'est utile
Dès que tu dois tester rapidement une API depuis le terminal — vérifier qu'un endpoint répond correctement, envoyer un corps JSON de test, inspecter les en-têtes d'une réponse —, HTTPie t'évite la gymnastique syntaxique de `curl` (guillemets imbriqués, en-têtes à spécifier manuellement) et te donne directement une réponse colorée et formatée, sans avoir besoin de la rediriger vers un outil externe comme `jq` juste pour la rendre lisible.

## Ressources
- 🎬 [HTTPie: The Easiest Way to Test APIs](https://www.youtube.com/watch?v=DOUedvrs01U) — YouTube (EN), ~8 min
- 🔗 [httpie/cli](https://github.com/httpie/cli) — dépôt GitHub officiel, documentation complète sur httpie.io (EN), ~12 min de lecture
- 📰 [curl vs HTTPie](https://daniel.haxx.se/docs/curl-vs-httpie.html) — Daniel Stenberg, auteur de curl (EN), ~5 min de lecture

## Exemple ou mini-exercice
Compare la même requête POST avec curl et avec HTTPie :
```bash
# Avec curl : syntaxe verbeuse, guillemets à gérer soi-même
curl -X POST https://api.exemple.com/utilisateurs \
  -H "Content-Type: application/json" \
  -d '{"nom": "Jean", "age": 30}'

# Avec HTTPie : syntaxe simplifiée, pas de guillemets à gérer
http POST api.exemple.com/utilisateurs nom=Jean age:=30
```
Installe HTTPie (`pip install httpie`, ou via ton gestionnaire de paquets), puis essaie d'envoyer une requête GET avec un en-tête d'authentification personnalisé :
```bash
http GET api.exemple.com/profil "Authorization:Bearer mon-token-secret"
```
Observe comment HTTPie colore et structure automatiquement la réponse JSON, sans configuration supplémentaire de ta part.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
