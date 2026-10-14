# EditorConfig

> Mercredi 14 octobre 2026 · Éditeurs & environnements de dev · Semaine 42

## En 5 lignes
EditorConfig est un standard simple pour maintenir des conventions de style de code cohérentes entre plusieurs éditeurs et IDE sur un même projet. Il repose sur un fichier texte `.editorconfig`, placé à la racine du dépôt, lu automatiquement par des plugins intégrés nativement ou installables dans la quasi-totalité des éditeurs modernes (VS Code, IntelliJ, Vim, Sublime Text...). On y définit, par type de fichier, des règles comme le style d'indentation (espaces ou tabulations), sa taille, le type de fin de ligne (LF ou CRLF), l'encodage des caractères, ou l'ajout automatique d'une ligne vide en fin de fichier. Contrairement à des outils comme Prettier ou ESLint qui formatent et analysent spécifiquement le code (JS, Python...), EditorConfig s'applique à tout type de fichier texte dans le projet, y compris les fichiers de configuration, Markdown ou YAML, et agit au niveau de l'éditeur lui-même plutôt qu'au moment du commit ou du build.

## Pourquoi c'est utile
Dès qu'une équipe mélange plusieurs éditeurs ou systèmes d'exploitation (Windows avec des fins de ligne CRLF, macOS/Linux avec du LF), EditorConfig évite les diffs Git parasites causés uniquement par des différences d'indentation ou de fin de ligne entre les machines des différents développeurs, sans nécessiter de pipeline de formatage complexe.

## Ressources
- 🎬 [What is .editorconfig - EditorConfig full Guide](https://www.youtube.com/watch?v=EvGXkL31CpI) — The Codeholic (EN), ~10 min
- 📰 [EditorConfig](https://editorconfig.org/) — documentation officielle, editorconfig.org (EN), ~6 min de lecture
- 🔗 [Why EditorConfig Still Matters (Even With Prettier Around)](https://dev.to/leapcell/why-editorconfig-still-matters-even-with-prettier-around-2cda) — DEV Community (EN), ~5 min de lecture

## Exemple ou mini-exercice
Crée un fichier `.editorconfig` à la racine d'un projet :
```ini
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

[*.md]
trim_trailing_whitespace = false
```
Ouvre ensuite un fichier `.js` et un fichier `.md` dans ton éditeur (avec le plugin EditorConfig installé si nécessaire) et vérifie que l'indentation automatique utilise bien 2 espaces, et que les espaces en fin de ligne sont supprimés partout sauf dans le Markdown (où ils peuvent avoir un sens, comme un retour à la ligne forcé).

## Mes 3 points retenus
1. 
2. 
3. 

---
- [ ] ⭐ Approfondir ce sujet dimanche
- [ ] 💛 Favori
