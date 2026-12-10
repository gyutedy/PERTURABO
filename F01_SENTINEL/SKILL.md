---
name: f01-sentinel
description: Capture le spécimen : métadonnées + transcript d'une vidéo cible, calcule l'outlier_score. Version DEV de la frégate SENTINEL (LONG). La version exécutable dans Gemini est f01-sentinel-gemini, avec l'ARCHIVUM embarquée.
---

# F01_SENTINEL — SENTINEL (LONG)

Capture le spécimen : métadonnées + transcript d'une vidéo cible, calcule l'outlier_score.

## Structure

```
F01_SENTINEL/
├── SKILL.md / REFERENCE.md     ← DEV
├── IN/ OUT/ CODEBASE/          ← code d'origine (préservé)
└── f01-sentinel-gemini/
    ├── SKILL.md                ← COMPORTEMENT COMPLET (tout dedans)
    └── references/
        ├── ARCHIVUM/           ← copie exacte (18 Mo)
        ├── CONTRACTS/          ← copie exacte
        └── LEDGER/liber_modele.json
```

## Entrées : URL YouTube (ou brief.json), langues
## Sorties : specimen.json

## Comportement transposé dans le skill Gemini

1. Détecter si c'est une vidéo ou une chaîne (RECON)
2. Récupérer métadonnées : titre, durée, vues, tags, date, miniature
3. Récupérer le transcript (SCRIBE, yt-dlp puis fallback)
4. Exporter le transcript au format demandé (FORGE : json/srt/txt)
5. Enrichir et calculer outlier_score (enrich.py)
6. Écrire specimen.json + check-in IW_CUSTOS

## Règle d'or

Le spécimen est une SOURCE d'analyse, jamais un contenu à réutiliser. Aucune image ni audio du démon ne sort de cette frégate.

## Interdit

Ne pas recopier le transcript dans un script. Ne pas télécharger d'images.

## Décision de non-modification

Le code d'origine dans `CODEBASE/` est **préservé tel quel**. Le Codex n'a rien
changé au pipeline local : il l'a seulement rendu exécutable dans Gemini.
