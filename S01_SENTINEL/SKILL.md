---
name: s01-sentinel
description: Version Short du Sentinel : capture un spécimen de 15-60s. Version DEV de la frégate SENTINEL (SHORT) (SHORT). La version exécutable dans Gemini est s01-sentinel-gemini, avec l'ARCHIVUM embarquée.
---

# S01_SENTINEL — SENTINEL (SHORT) (SHORT)

Version Short du Sentinel : capture un spécimen de 15-60s.

## Structure

```
S01_SENTINEL/
├── SKILL.md / REFERENCE.md     ← DEV
├── IN/ OUT/ CODEBASE/          ← code d'origine (préservé)
└── s01-sentinel-gemini/
    ├── SKILL.md                ← COMPORTEMENT COMPLET (tout dedans)
    └── references/
        ├── ARCHIVUM/           ← copie exacte (18 Mo)
        ├── CONTRACTS/          ← copie exacte
        └── LEDGER/liber_modele.json
```

## Entrées : URL Short + langues
## Sorties : specimen.json (format court)

## Comportement transposé dans le skill Gemini

1. Détecter vidéo/chaîne
2. Récupérer métadonnées courtes
3. Récupérer transcript
4. Calculer outlier_score
5. check-in IW_CUSTOS

## Règle d'or

Même rigueur que F01, mais format SHORT. Ne jamais mixer avec les contrats LONG.

## Interdit

Ne pas utiliser skeleton_checklist.json (LONG) : utiliser skeleton_checklist_short.json.

## Décision de non-modification

Le code d'origine dans `CODEBASE/` est **préservé tel quel**. Le Codex n'a rien
changé au pipeline local : il l'a seulement rendu exécutable dans Gemini.
