---
name: s03-forgeward
description: Forge le script Short original sur le squelette court. Version DEV de la frégate FORGEWARD (SHORT) (SHORT). La version exécutable dans Gemini est s03-forgeward-gemini, avec l'ARCHIVUM embarquée.
---

# S03_FORGEWARD — FORGEWARD (SHORT) (SHORT)

Forge le script Short original sur le squelette court.

## Structure

```
S03_FORGEWARD/
├── SKILL.md / REFERENCE.md     ← DEV
├── IN/ OUT/ CODEBASE/          ← code d'origine (préservé)
└── s03-forgeward-gemini/
    ├── SKILL.md                ← COMPORTEMENT COMPLET (tout dedans)
    └── references/
        ├── ARCHIVUM/           ← copie exacte (18 Mo)
        ├── CONTRACTS/          ← copie exacte
        └── LEDGER/liber_modele.json
```

## Entrées : skeleton.json SHORT + niche + durée
## Sorties : script.json + timing.json

## Comportement transposé dans le skill Gemini

1. Charger le squelette court
2. Écrire script 15-60s
3. Hook dans les 3 premières secondes
4. Caler timing
5. Écrire outputs

## Règle d'or

Respecter shorts_doctrine.md. 3-8 mots par phrase, structure Hook -> Explain -> Foreshadow -> Reveal.

## Interdit

Ne pas réutiliser les mots du spécimen. Ne pas dépasser la durée cible.

## Décision de non-modification

Le code d'origine dans `CODEBASE/` est **préservé tel quel**. Le Codex n'a rien
changé au pipeline local : il l'a seulement rendu exécutable dans Gemini.
