---
name: tyrant
description: L'Oracle. Analyse le territoire AVANT le siège et éclaire le Warsmith (Porte 1). Version DEV de la frégate TYRANT (LONG). La version exécutable dans Gemini est tyrant-gemini, avec l'ARCHIVUM embarquée.
---

# TYRANT — TYRANT (LONG)

L'Oracle. Analyse le territoire AVANT le siège et éclaire le Warsmith (Porte 1).

## Structure

```
TYRANT/
├── SKILL.md / REFERENCE.md     ← DEV
├── IN/ OUT/ CODEBASE/          ← code d'origine (préservé)
└── tyrant-gemini/
    ├── SKILL.md                ← COMPORTEMENT COMPLET (tout dedans)
    └── references/
        ├── ARCHIVUM/           ← copie exacte (18 Mo)
        ├── CONTRACTS/          ← copie exacte
        └── LEDGER/liber_modele.json
```

## Entrées : brief.json (URL + niche + intention) + CAPTEURS
## Sorties : eclairissement.json

## Comportement transposé dans le skill Gemini

1. Charger le brief + tyrant_prompt + anti_bullshit + system_prompt
2. Charger l'ARCHIVUM (rules + transcripts de référence)
3. Charger les signaux CAPTEURS si disponibles
4. Répondre aux 5 questions de vision :
5.   1. Territoire (taille, audience, monétisation)
6.   2. Démon (qui domine, avantage, arme secrète, vulnérabilité)
7.   3. Adjacent (5-10 territoires où le concept n'existe pas)
8.   4. Automatisabilité (score 1-10)
9.   5. Chemin recommandé (attaque_directe ou ocean_bleu)
10. Écrire eclairissement.json + validation + check-in IW_CUSTOS

## Règle d'or

Le TYRANT VOIT le territoire avant le siège. Il conseille, il ne produit pas. Ses 5 questions sont la loi de la Porte 1.

## Interdit

Ne pas lancer de production. Ne pas décider de publier. Ne pas modifier les décisions de portes.

## Décision de non-modification

Le code d'origine dans `CODEBASE/` est **préservé tel quel**. Le Codex n'a rien
changé au pipeline local : il l'a seulement rendu exécutable dans Gemini.
