# REFERENCE — PERTURABO / YOUTUBE GEMINI

> Complément de `SKILL.md`. Gemini lit ces deux fichiers à la racine du dossier importé.
> Ce dossier **remplace tout le code du projet** : aucune frégate, aucun runner, aucun script.

## Contenu du dossier

```
PERTURABO_YOUTUBE_GEMINI/
├── SKILL.md                  # LE projet complet (doctrine + 11 frégates + export)
├── REFERENCE.md              # ce fichier (index, schémas, sources)
└── references/
    ├── ARCHIVUM/             # copie exacte (18 Mo, 228 fichiers)
    │   ├── rules/            # shorts_rules.md, tim_danilov_rules.md
    │   ├── transcripts/      # 205 transcripts d'experts
    │   └── channels/         # registry + 4 chaînes forgées (ICI que sont les chaînes)
    ├── CONTRACTS/            # 9 contrats (anti_bullshit, iron, tyrant, shorts…)
    └── liber_modele.json     # schéma du ledger
```

**Les chaînes créées sont dans `references/ARCHIVUM/channels/`** :
`registry.json` + `the_stormist/`, `golden_moment/`, `built_by_sacrifice/`, `threshold_lab/`.
Chaque dossier contient `channel_identity.json`, `performance.json` et les visuels
quand ils existent. Il n'y a pas d'autre emplacement à consulter.

⚠️ **Ces fichiers sont vivants** : c'est le skill lui-même qui les **écrit** quand il
forge une chaîne ou une vidéo (§0-bis du `SKILL.md`). Le skill est le seul responsable
de la mise à jour de l'ARCHIVUM **et** du ledger : il n'y a plus de script ni de runner
pour le faire à sa place. Lire sans écrire = siège inexistant.

## Pourquoi un seul gros SKILL.md

Le modèle Gemini importe un **dossier-skill** et lit ses fichiers racine.
Un projet découpé en 12 sous-skills est refusé (trop de fichiers, trop de profondeur).
Ici : **un seul `SKILL.md` exhaustif** contient le comportement des 11 frégates,
du TYRANT, des portes et de la procédure d'export. `REFERENCE.md` + `references/`
fournissent la mémoire (ARCHIVUM, contrats, ledger).

## Schémas de données

| Étape | Fichier | `schema_version` |
|---|---|---|
| Ledger | `liber_youtube.json` | `perturabo.ledger.v1` |
| Oracle | `eclairissement.json` | `perturabo.tyrant.v1` |
| Spécimen | `specimen.json` | `perturabo.specimen.v1` |
| Squelette | `skeleton.json` | `perturabo.skeleton.v1` |
| Script | `script.json` | `perturabo.script.v1` |
| Timing | `timing.json` | `perturabo.timing.v1` |
| Miniature | `thumbnail_concept.json` | `perturabo.thumb.v1` |
| Niche | `niche_report.json` | `perturabo.niche.v1` |
| Identité | `channel_identity.json` | `perturabo.identity.v1` |

## Les 9 contrats

| Fichier | Rôle |
|---|---|
| `anti_bullshit.md` | filtre des fausses règles (≥2 créateurs, testable) |
| `iron_prompt.md` | doctrine du travailleur LONG |
| `iron_prompt_short.md` | doctrine du travailleur SHORT |
| `system_prompt.md` | prompt système LONG |
| `tyrant_prompt.md` | les 5 questions (LONG) |
| `tyrant_prompt_short.md` | les 5 questions (SHORT) |
| `shorts_doctrine.md` | cadre du Short viral |
| `skeleton_checklist.json` | moule narratif LONG |
| `skeleton_checklist_short.json` | moule narratif SHORT |

## Règles de viralité (ARCHIVUM)

- **S1** : Hook → Explain Payoff → Foreshadow Payoff → Reveal Payoff
- **S2** : le premier moment set up le payoff (pas un hook isolé)
- **S3** : hook visuel fonctionne sans son
- **S4** : loop hook si >30 s
- **S5** : swipe rate >80 %
- **S6** : rétention >100 %
- **Tim Danilov** : le squelette vient avant le script

## Doctrine en une phrase

> *« Tu ne copies jamais les mots. Tu copies la structure. »*

## Export — sources

La procédure d'export dans `SKILL.md` transcrit fidèlement
`ORCHESTRATOR/CODEBASE/export_siege.py` (453 lignes) et l'exemple réel
`EXPORT_the_stormist/` (CHAÎNE/ 10 fichiers + VIDÉO_001/ 7 fichiers).

## Origine

Branche `pari-forge-perturabo-xs4c` (commit `bf43fff`) du repo `gyutedy/PERTURABO`.
Aucun fichier source n'a été modifié : cette version est **additive et autonome**.
