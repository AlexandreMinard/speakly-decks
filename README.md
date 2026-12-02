# Fiches Speakly

Paquets de cartes de la bibliothèque Speakly (app de révision espacée pour l'oral).
Ce dépôt ne contient que les fiches ; l'app lit `catalog.json` et télécharge les paquets nouveaux ou modifiés.

| Paquet | Langue | Cartes | Description | Fichier |
|---|---|---|---|---|
| Anglais oral | en | 110 | 110 expressions de conversation en 11 catégories | `anglais_oral_expressions.txt` |
| Coréen – premiers pas | ko | 70 | 70 expressions essentielles, avec prononciation et exemples | `coreen_expressions.txt` |
| Coréen – K-dramas | ko | 30 | 30 répliques cultes des séries coréennes (langage familier) | `coreen_kdramas.txt` |

## Format
Texte UTF-8, une carte par ligne, colonnes séparées par `|`, compatible avec l'import Anki.
En-têtes : `#language:` (code ISO), `#deck:` (nom du paquet), `#summary:`, `#legacy:` (anciens noms),
`#columns:` (Français | expression | Prononciation | Exemple | Traduction | Catégorie), `#tags column:N` (catégorie).
