---
name: f04-herald
description: Conçoit la miniature originale à partir du squelette VISUEL du démon. Version DEV de la frégate HERALD (LONG). La version exécutable dans Gemini est f04-herald-gemini, avec l'ARCHIVUM embarquée.
---

# F04_HERALD — HERALD (LONG)

Conçoit la miniature originale à partir du squelette VISUEL du démon.

## Structure

```
F04_HERALD/
├── SKILL.md / REFERENCE.md     ← DEV
├── IN/ OUT/ CODEBASE/          ← code d'origine (préservé)
└── f04-herald-gemini/
    ├── SKILL.md                ← COMPORTEMENT COMPLET (tout dedans)
    └── references/
        ├── ARCHIVUM/           ← copie exacte (18 Mo)
        ├── CONTRACTS/          ← copie exacte
        └── LEDGER/liber_modele.json
```

## Entrées : source_thumbnail + script + title
## Sorties : thumbnail.png + thumbnail_concept.json

## Comportement transposé dans le skill Gemini

1. Analyser la miniature source (metrics : brightness, contrast, composition)
2. Extraire le squelette VISUEL (style, composition, encodage couleur, curiosity gap)
3. Imaginer un concept original pour la nouvelle niche
4. Générer l'image via image_generator
5. Décrire le concept en JSON (visual_skeleton + visual_metrics)
6. Écrire les outputs + check-in IW_CUSTOS

## Règle d'or

On reprend la GRAMMAIRE visuelle (contraste, lisibilité mobile, curiosité), pas l'image. Le PNG produit est neuf.

## Interdit

Ne pas recopier la miniature source. Ne pas utiliser le logo du démon.

## Décision de non-modification

Le code d'origine dans `CODEBASE/` est **préservé tel quel**. Le Codex n'a rien
changé au pipeline local : il l'a seulement rendu exécutable dans Gemini.
