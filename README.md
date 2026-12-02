# Fiches Speakly

Paquets de cartes de la bibliothèque Speakly (app de révision espacée pour l'oral).
Ce dépôt ne contient que les fiches ; l'app lit `catalog.json` et télécharge les paquets nouveaux ou modifiés.

| Paquet | Langue | Cartes | Description | Fichier |
|---|---|---|---|---|
| Anglais – Nombres | en | 48 | 48 cartes : compter, grands nombres, heure, dates, prix et calculs | `anglais_nombres.txt` |
| Anglais oral | en | 110 | 110 expressions de conversation en 11 catégories | `anglais_oral_expressions.txt` |
| Anglais – Phrasal verbs | en | 32 | 32 verbes à particule indispensables à l'oral, avec exemples | `anglais_phrasal_verbs.txt` |
| Anglais – Au restaurant | en | 30 | 30 phrases pour réserver, commander, parler allergies et payer | `anglais_restaurant.txt` |
| Anglais – Small talk | en | 30 | 30 phrases pour engager et entretenir une conversation légère | `anglais_small_talk.txt` |
| Anglais – Travail et réunions | en | 30 | 30 phrases pour les réunions, les appels, les e-mails et le quotidien au bureau | `anglais_travail.txt` |
| Anglais – Voyage | en | 32 | 32 phrases pour l'aéroport, l'hôtel, les transports et les directions | `anglais_voyage.txt` |
| Coréen – Émotions et réactions | ko | 25 | 25 façons de dire ce qu'on ressent et de réagir dans la conversation | `coreen_emotions.txt` |
| Coréen – premiers pas | ko | 70 | 70 expressions essentielles, avec prononciation et exemples | `coreen_expressions.txt` |
| Coréen – K-dramas | ko | 30 | 30 répliques cultes des séries coréennes (langage familier) | `coreen_kdramas.txt` |
| Coréen – Nombres | ko | 51 | 51 cartes : nombres sino-coréens et natifs, compteurs, âge, heure, dates et prix | `coreen_nombres.txt` |
| Coréen – Restaurant et café | ko | 30 | 30 phrases pour commander, manger épicé (ou pas), trinquer et payer | `coreen_restaurant.txt` |
| Coréen – Shopping | ko | 26 | 26 phrases pour essayer, choisir, payer, échanger et faire détaxer | `coreen_shopping.txt` |
| Coréen – Voyage et transports | ko | 30 | 30 phrases pour le métro, le bus, le train, le taxi, l'hôtel et les visites | `coreen_voyage.txt` |

## Format
Texte UTF-8, une carte par ligne, colonnes séparées par `|`, compatible avec l'import Anki.
En-têtes : `#language:` (code ISO), `#deck:` (nom du paquet), `#summary:`, `#legacy:` (anciens noms),
`#columns:` (Français | expression | Prononciation | Exemple | Traduction | Catégorie), `#tags column:N` (catégorie).
