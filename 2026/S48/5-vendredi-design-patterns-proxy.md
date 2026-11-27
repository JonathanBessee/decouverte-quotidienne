# Le pattern Proxy

> Vendredi 27 novembre 2026 · Design Patterns · Semaine 48

## En 5 lignes
Le Proxy est un patron de conception structurel qui fournit un objet de substitution contrôlant l'accès à un autre objet, appelé le « sujet réel ». Le proxy implémente exactement la même interface que ce sujet réel, ce qui le rend indiscernable de ce dernier pour le code appelant — celui-ci continue d'appeler les mêmes méthodes sans jamais savoir s'il parle au véritable objet ou à son proxy. Mais le proxy peut ajouter un comportement supplémentaire avant ou après de déléguer l'appel : un « virtual proxy » retarde la création d'un objet coûteux jusqu'à son premier usage réel (chargement paresseux), un « protection proxy » vérifie des permissions avant d'autoriser l'accès, et d'autres variantes ajoutent de la journalisation ou de la mise en cache. C'est souvent confondu avec le pattern Decorator, qui ajoute lui aussi un comportement autour d'un objet existant, mais dans une intention différente : le Decorator enrichit un comportement (il ajoute de nouvelles capacités), alors que le Proxy contrôle l'accès à un comportement déjà existant (il ne l'enrichit pas, il le filtre ou le retarde).

## Pourquoi c'est utile
Dès que tu dois charger un objet coûteux (une image haute résolution, une connexion réseau) uniquement s'il est réellement utilisé, ou dès que tu dois vérifier des permissions avant d'autoriser un accès, le pattern Proxy te permet d'insérer cette logique de façon totalement transparente pour le code appelant : celui-ci continue à utiliser l'objet exactement comme avant, sans savoir qu'un intermédiaire s'est glissé entre lui et l'objet réel.

## Ressources
- 📰 [Proxy](https://refactoring.guru/design-patterns/proxy) — Refactoring Guru (EN), ~10 min de lecture
- 🔗 [faif/python-patterns](https://github.com/faif/python-patterns) — collection de design patterns en Python, voir `patterns/structural/proxy.py` (EN), ~10 min de lecture
- 📰 [In my opinion, what is the difference between Decorator and Proxy pattern?](https://dev.to/ms314006/in-my-opinion-what-is-the-difference-between-decorator-and-proxy-pattern-2bh) — DEV Community (EN), ~8 min de lecture

## Exemple ou mini-exercice
Illustre le principe avec un virtual proxy pour une image coûteuse à charger :
```java
interface Image {
    void afficher();
}

class ImageReelle implements Image {
    private String fichier;
    public ImageReelle(String fichier) {
        this.fichier = fichier;
        chargerDepuisDisque(); // opération coûteuse
    }
    private void chargerDepuisDisque() { System.out.println("Chargement de " + fichier); }
    public void afficher() { System.out.println("Affichage de " + fichier); }
}

class ImageProxy implements Image {
    private String fichier;
    private ImageReelle imageReelle; // null tant que non utilisée

    public ImageProxy(String fichier) { this.fichier = fichier; }

    public void afficher() {
        if (imageReelle == null) {
            imageReelle = new ImageReelle(fichier); // chargement différé au premier affichage réel
        }
        imageReelle.afficher();
    }
}
```
Le code appelant manipule `ImageProxy` exactement comme s'il manipulait `ImageReelle`, sans jamais savoir que le chargement coûteux a été différé. Modifie maintenant ce proxy pour qu'il journalise (`System.out.println`) chaque appel à `afficher()`, en plus du chargement différé — sans toucher une seule ligne de la classe `ImageReelle`.

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
