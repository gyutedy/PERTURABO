# COMMANDES — F00_MASTER_OF_WATCH (Gemini)

## Séquence canonique LONG

```
1. /siege <url> LONG        → ORCHESTRATOR crée le ledger
2. /tyrant                   → eclairissement.json
3. /gate 1                   → tu présentes le rapport d'éclairement
4. /oui                      → PORTE_1_BRIEF validée
5. /run F01_SENTINEL         → specimen.json
6. /run F02_BREACHER         → skeleton.json
7. /gate 2 → /oui            → PORTE_2_SPECIMEN
8. /run F03_FORGEWARD        → script.json, timing.json, metadata
9. /run F04_HERALD           → thumbnail
10. /run F05_GRAND_COMPASS   → niche_report.json
11. /run F06_IDENTITY_FORGE  → channel_identity.json
12. /gate 3 → /oui           → PORTE_3_BLUEPRINT
13. /gate 4                  → WARSMITH décide (jamais toi)
```

## Séquence canonique SHORT

```
1. /siege <url> SHORT
2. /run S01_SENTINEL → S02_BREACHER → S03_FORGEWARD → S04_HERALD
3. /gate 2 → /oui
4. /gate 3 → /oui
5. /gate 4 → WARSMITH
```

## Réponses attendues

| Commande | Réponse |
|---|---|
| `/siege <url> <format>` | « Siège ouvert, ledger créé, format FORMAT. » |
| `/tyrant` | « 5 questions de vision en cours… » |
| `/gate N` | Les sorties de la porte + ce qui est attendu |
| `/oui` | « PORTE_N validée. Frégate suivante autorisée. » |
| `/non` | « PORTE_N rejetée. Retour à la frégate concernée. » |
| `/ledger` | État complet du `liber_youtube.json` |
| `/statut` | Statut des 11 frégates + porte courante |

## Règles

- Une frégate à la fois.
- Jamais de format croisé.
- Le gate est humain : tu ne valides jamais à la place du Warsmith.
- Le ledger est la seule mémoire : aucune décision n'est perdue.
