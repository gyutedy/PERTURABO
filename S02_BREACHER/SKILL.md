---
name: s02-breacher
description: Extrait le squelette viral court (hook 3s, rétention, payoff). Version DEV de la frégate BREACHER (SHORT) (SHORT). La version exécutable dans Gemini est s02-breacher-gemini, avec l'ARCHIVUM embarquée.
---

# S02_BREACHER — BREACHER (SHORT) (SHORT)

Extrait le squelette viral court (hook 3s, rétention, payoff).

## Structure

```
S02_BREACHER/
├── SKILL.md / REFERENCE.md     ← DEV
├── IN/ OUT/ CODEBASE/          ← code d'origine (préservé)
└── s02-breacher-gemini/
    ├── SKILL.md                ← COMPORTEMENT COMPLET (tout dedans)
    └── references/
        ├── ARCHIVUM/           ← copie exacte (18 Mo)
        ├── CONTRACTS/          ← copie exacte
        └── LEDGER/liber_modele.json
```

## Entrées : specimen.json + contrats SHORT
## Sorties : skeleton.json (format court)

## Comportement transposé dans le skill Gemini

1. Charger skeleton_checklist_short + shorts_doctrine + iron_prompt_short
2. Identifier Hook / Retention / Payoff / Loop
3. Hook visuel fonctionne SANS SON (règle S3)
4. Filtrer anti_bullshit
5. Écrire skeleton.json

## Règle d'or

Le squelette court est régi par shorts_doctrine.md, pas par la doctrine LONG.

## Interdit

Ne pas appliquer les règles LONG. Ne pas copier les mots du démon.

## Décision de non-modification

Le code d'origine dans `CODEBASE/` est **préservé tel quel**. Le Codex n'a rien
changé au pipeline local : il l'a seulement rendu exécutable dans Gemini.
