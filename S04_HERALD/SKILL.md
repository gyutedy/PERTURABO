---
name: s04-herald
description: Conçoit la miniature/couverture Short originale. Version DEV de la frégate HERALD (SHORT) (SHORT). La version exécutable dans Gemini est s04-herald-gemini, avec l'ARCHIVUM embarquée.
---

# S04_HERALD — HERALD (SHORT) (SHORT)

Conçoit la miniature/couverture Short originale.

## Structure

```
S04_HERALD/
├── SKILL.md / REFERENCE.md     ← DEV
├── IN/ OUT/ CODEBASE/          ← code d'origine (préservé)
└── s04-herald-gemini/
    ├── SKILL.md                ← COMPORTEMENT COMPLET (tout dedans)
    └── references/
        ├── ARCHIVUM/           ← copie exacte (18 Mo)
        ├── CONTRACTS/          ← copie exacte
        └── LEDGER/liber_modele.json
```

## Entrées : script SHORT + titre
## Sorties : thumbnail.png + concept

## Comportement transposé dans le skill Gemini

1. Analyser le squelette visuel court
2. Concevoir concept original
3. Lisibilité mobile maximale
4. Générer image
5. Écrire concept JSON

## Règle d'or

Même doctrine visuelle que F04, mais contrainte Short (texte court, contraste extrême).

## Interdit

Ne pas recopier la miniature source.

## Décision de non-modification

Le code d'origine dans `CODEBASE/` est **préservé tel quel**. Le Codex n'a rien
changé au pipeline local : il l'a seulement rendu exécutable dans Gemini.
