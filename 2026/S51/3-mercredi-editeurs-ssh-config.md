# Le fichier ~/.ssh/config

> Mercredi 16 décembre 2026 · Éditeurs & environnements de dev · Semaine 51

## En 5 lignes
Le fichier `~/.ssh/config` permet de définir des alias d'hôtes SSH avec tous leurs paramètres de connexion habituels (adresse, utilisateur, port, clé privée à utiliser), pour ne plus avoir à retaper une longue commande `ssh` à chaque connexion. Au-delà de ce simple raccourci, il permet aussi d'utiliser `ProxyJump` pour se connecter automatiquement à une machine via un rebond (un bastion ou jump host), sans avoir besoin de deux commandes SSH imbriquées manuellement : le client SSH établit lui-même la chaîne de connexions. Enfin, les directives `ControlMaster`, `ControlPath` et `ControlPersist` permettent de multiplexer plusieurs connexions SSH vers un même hôte à travers une seule connexion TCP sous-jacente, gardée ouverte pendant une durée configurable : chaque nouvelle connexion vers ce même hôte devient alors quasi instantanée, car elle réutilise la connexion déjà établie et authentifiée.

## Pourquoi c'est utile
Sans ce fichier, se connecter régulièrement à plusieurs serveurs distants via un bastion oblige à retaper systématiquement des commandes `ssh` longues et sujettes aux erreurs, et chaque nouvelle connexion répète intégralement la négociation TLS/l'authentification, ce qui ajoute une latence perceptible à chaque commande ; avec un `~/.ssh/config` bien structuré, taper simplement `ssh prod-bastion` ou `ssh prod-db` suffit, et les connexions répétées vers un même serveur deviennent quasi immédiates grâce au multiplexage.

## Ressources
- 📰 [Using the SSH Config File](https://linuxize.com/post/using-the-ssh-config-file/) — Linuxize (EN), ~11 min de lecture
- 📰 [ssh_config(5)](https://man.openbsd.org/ssh_config) — documentation officielle OpenSSH (EN), ~18 min de lecture
- 🔗 [SSH Config Cheatsheet](https://linuxize.com/cheatsheet/ssh-config/) — Linuxize (EN), ~5 min de lecture

## Exemple ou mini-exercice
Un fichier `~/.ssh/config` combinant alias, ProxyJump et multiplexage :
```
Host bastion
    HostName bastion.exemple.com
    User jean
    IdentityFile ~/.ssh/id_ed25519_bastion

Host prod-db
    HostName 10.0.5.12
    User jean
    ProxyJump bastion
    ControlMaster auto
    ControlPath ~/.ssh/sockets/%r@%h-%p
    ControlPersist 10m
```
Avec cette configuration, `ssh prod-db` se connecte automatiquement via `bastion` sans commande intermédiaire, et toute connexion suivante vers `prod-db` dans les 10 minutes réutilise la connexion déjà ouverte. Essaie de créer le dossier `~/.ssh/sockets` (requis par `ControlPath`) puis chronomètre une seconde connexion `ssh prod-db` pour constater la différence de vitesse par rapport à la première.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
