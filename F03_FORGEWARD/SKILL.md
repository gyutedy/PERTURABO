---
name: f03-forgeward
description: Forge le script original en appliquant le squelette à une Nouvelle niche. Version DEV de la frégate FORGEWARD (LONG). La version exécutable dans Gemini est f03-forgeward-gemini, avec l'ARCHIVUM embarquée.
---

# F03_FORGEWARD — FORGEWARD (LONG)

Forge le script original en appliquant le squelette à une Nouvelle niche.

## Structure

```
F03_FORGEWARD/
├── SKILL.md / REFERENCE.md     ← DEV
├── IN/ OUT/ CODEBASE/          ← code d'origine (préservé)
└── f03-forgeward-gemini/
    ├── SKILL.md                ← COMPORTEMENT COMPLET (tout dedans)
    └── references/
        ├── ARCHIVUM/           ← copie exacte (18 Mo)
        ├── CONTRACTS/          ← copie exacte
        └── LEDGER/liber_modele.json
```

## Entrées : skeleton.json + brief (niche, format, durée)
## Sorties : script.json + script_raw.txt + timing.json + metadata.txt

## Comportement transposé dans le skill Gemini

1. Charger le squelette (la loi) + les contrats
2. Respecter META_01 + META_02 (structure et anti-décalage)
3. Écrire un script 100% original sur la niche demandée
4. Caler le timing sur la durée cible
5. Générer title, description, tags
6. Écrire les 4 outputs + check-in IW_CUSTOS

## Règle d'or

Fidélité au squelette, originalité du contenu. Si une règle ARCHIVUM contredit une instruction, l'ARCHIVUM prime.

## Interdit

Ne pas réutiliser les mots du spécimen. Ne pas décaler le timing.

## Décision de non-modification

Le code d'origine dans `CODEBASE/` est **préservé tel quel**. Le Codex n'a rien
changé au pipeline local : il l'a seulement rendu exécutable dans Gemini.
