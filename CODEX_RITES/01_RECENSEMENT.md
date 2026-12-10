# RITE I — RECENSEMENT — PERTURABO/YOUTUBE LIGHT

> Branche source : `pari-forge-perturabo-xs4c` (commit `bf43fff`) du repo `gyutedy/PERTURABO`.

## Existant

Monde `MONDES_FORGES/YOUTUBE` : 365 fichiers, 21 Mo, 33 scripts Python.

| Bloc | Contenu | État réel |
|---|---|---|
| ARCHIVUM | 18 Mo · 205 transcripts · rules · 4 chaînes | ✅ **Trésor** |
| CONTRACTS | 9 fichiers (anti_bullshit, iron, tyrant, skeletons, shorts_doctrine) | ✅ solide |
| F01→F06 | LONG : specimen, skeleton, script, thumbnail, niche, identity | ✅ outputs réels |
| TYRANT | eclairissement.json réel | ✅ |
| S01→S04 | SHORT : squelettes de code, logs vides | 🟡 à transposer quand même |
| CAPTEURS | iron_sentinel, pattern_capture, alert_system | 🟡 codé, non prouvé |
| ORCHESTRATOR | 4 portes + ledger | ✅ codé |
| IW_CUSTOS.py | gardien | ✅ |
| liber_youtube.json | ledger (tout `pending`) | ✅ schéma |

## Où sont les chaînes créées

- `ARCHIVUM/channels/<slug>/` : identités vives (registry + channel_identity + logo/banner/performance) —
  `the_stormist`, `golden_moment`, `built_by_sacrifice`, `threshold_lab`.
- `EXPORT_the_stormist/` : export livrable (`CHAÎNE/` + `VIDÉO_001/`).

## Ce qui ne change PAS (décision utilisateur)

- Nomenclature des frégates **exactement conservée**.
- Séparation **LONG / SHORT stricte** (F vs S, contrats séparés).
- Le code d'origine dans `CODEBASE/` est préservé.
- Les chaînes créées restent dans `ARCHIVUM/channels/` et `EXPORT_*`.

## Ce qui est ajouté

- 11 frégates converties en **skills Gemini** avec comportement complet dans `SKILL.md`.
- **ARCHIVUM copiée intégralement** dans chaque `-gemini/references/` (18 Mo × 11).
- `liber_modele.json` (copie du ledger).
- Règle Codex §7 « ARCHIVUM embarquée ».
- `F00_MASTER_OF_WATCH` avec garde LONG/SHORT et 4 portes.

## Verdict

Recensement terminé. Rien n'a été modifié dans le monde d'origine.
