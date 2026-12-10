---
name: f06-identity-forge
description: Forge l'identité complète de la chaîne : nom, handle, logo, banner, ton, tags. Version DEV de la frégate IDENTITY_FORGE (LONG). La version exécutable dans Gemini est f06-identity-forge-gemini, avec l'ARCHIVUM embarquée.
---

# F06_IDENTITY_FORGE — IDENTITY_FORGE (LONG)

Forge l'identité complète de la chaîne : nom, handle, logo, banner, ton, tags.

## Structure

```
F06_IDENTITY_FORGE/
├── SKILL.md / REFERENCE.md     ← DEV
├── IN/ OUT/ CODEBASE/          ← code d'origine (préservé)
└── f06-identity-forge-gemini/
    ├── SKILL.md                ← COMPORTEMENT COMPLET (tout dedans)
    └── references/
        ├── ARCHIVUM/           ← copie exacte (18 Mo)
        ├── CONTRACTS/          ← copie exacte
        └── LEDGER/liber_modele.json
```

## Entrées : niche_report.json + specimen.json
## Sorties : channel_identity.json + logo.png + banner.png + CHANNEL_REGISTRY

## Comportement transposé dans le skill Gemini

1. Choisir la niche retenue
2. Générer 10 noms classés (memorability, SEO, brand)
3. Dériver le tone_of_voice automatiquement
4. Générer logo + banner via image_generator
5. Écrire channel_identity.json et mettre à jour ARCHIVUM/channels/registry.json
6. Initialiser performance.json + check-in IW_CUSTOS

## Règle d'or

Le nom est un MIROIR STRUCTUREL du démon (ex. The Escalist -> The Stormist), jamais une copie de marque.

## Interdit

Ne pas reprendre le nom exact ni le logo d'une chaîne existante.

## Décision de non-modification

Le code d'origine dans `CODEBASE/` est **préservé tel quel**. Le Codex n'a rien
changé au pipeline local : il l'a seulement rendu exécutable dans Gemini.
