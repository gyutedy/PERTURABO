---
name: f02-breacher
description: Extrait le SQUELETTE narratif du spécimen (structure virale), pas son contenu. Version DEV de la frégate BREACHER (LONG). La version exécutable dans Gemini est f02-breacher-gemini, avec l'ARCHIVUM embarquée.
---

# F02_BREACHER — BREACHER (LONG)

Extrait le SQUELETTE narratif du spécimen (structure virale), pas son contenu.

## Structure

```
F02_BREACHER/
├── SKILL.md / REFERENCE.md     ← DEV
├── IN/ OUT/ CODEBASE/          ← code d'origine (préservé)
└── f02-breacher-gemini/
    ├── SKILL.md                ← COMPORTEMENT COMPLET (tout dedans)
    └── references/
        ├── ARCHIVUM/           ← copie exacte (18 Mo)
        ├── CONTRACTS/          ← copie exacte
        └── LEDGER/liber_modele.json
```

## Entrées : specimen.json + contrats
## Sorties : skeleton.json

## Comportement transposé dans le skill Gemini

1. Charger skeleton_checklist.json + anti_bullshit.md depuis CONTRACTS
2. Identifier le type de squelette (ex. PURE_ESCALATION_TAXONOMY)
3. Découper : Hook, Promise, Rehooks, Escalade, Payoff, Closure
4. Pour chaque bloc : type, phrase ABSTRAITE (jamais la phrase originale), émotion cible
5. Filtrer avec anti_bullshit : garder les patterns répétables uniquement
6. Écrire skeleton.json + check-in IW_CUSTOS

## Règle d'or

Le squelette est le MOULE. On copie la STRUCTURE, jamais les mots. C'est la règle absolue de l'IRON.

## Interdit

Ne pas mettre de phrase exacte de la vidéo source. Ne pas inventer de règle non validée par anti_bullshit.

## Décision de non-modification

Le code d'origine dans `CODEBASE/` est **préservé tel quel**. Le Codex n'a rien
changé au pipeline local : il l'a seulement rendu exécutable dans Gemini.
