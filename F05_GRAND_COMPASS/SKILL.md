---
name: f05-grand-compass
description: Trouve les territoires adjacents (niche bending) où le concept n'existe pas encore. Version DEV de la frégate GRAND_COMPASS (LONG). La version exécutable dans Gemini est f05-grand-compass-gemini, avec l'ARCHIVUM embarquée.
---

# F05_GRAND_COMPASS — GRAND_COMPASS (LONG)

Trouve les territoires adjacents (niche bending) où le concept n'existe pas encore.

## Structure

```
F05_GRAND_COMPASS/
├── SKILL.md / REFERENCE.md     ← DEV
├── IN/ OUT/ CODEBASE/          ← code d'origine (préservé)
└── f05-grand-compass-gemini/
    ├── SKILL.md                ← COMPORTEMENT COMPLET (tout dedans)
    └── references/
        ├── ARCHIVUM/           ← copie exacte (18 Mo)
        ├── CONTRACTS/          ← copie exacte
        └── LEDGER/liber_modele.json
```

## Entrées : specimen.json + skeleton.json
## Sorties : niche_report.json

## Comportement transposé dans le skill Gemini

1. Charger le concept et le format identifiés
2. Lancer web_search (DuckDuckGo, gratuit) sur les territoires voisins
3. Proposer 5-10 niches : audience, monétisation, difficulté
4. Appliquer anti_bullshit (récurrence ≥ 2 créateurs)
5. Classer par potentiel et écrire niche_report.json

## Règle d'or

Un océan bleu = un territoire vide, pas un plagiat. Justifier chaque proposition par une donnée observable.

## Interdit

Ne pas proposer une niche déjà saturée par le démon identifié.

## Décision de non-modification

Le code d'origine dans `CODEBASE/` est **préservé tel quel**. Le Codex n'a rien
changé au pipeline local : il l'a seulement rendu exécutable dans Gemini.
