# REFERENCE — PERTURABO / YOUTUBE DRIVE-NATIVE

> Complément de `SKILL.md`. Gemini lit ces deux fichiers à la racine du dossier importé.
> Ce dossier ne contient **aucune donnée** : toute la mémoire est dans Google Drive.

## Pourquoi cette version

Les versions précédentes embarquaient l'ARCHIVUM (18 Mo) dans le dossier-skill.
Gemini les refusait (trop gros). Ici, le skill ne contient que **2 fichiers** (~20 Ko) et
**va chercher l'ARCHIVUM dans Drive**. C'est le format qui fonctionne (cf. `pari-decideur`).

## Dossier

```
PERTURABO_YOUTUBE_DRIVE/
├── SKILL.md        # LE projet complet + instructions Drive (à importer dans Gemini)
├── REFERENCE.md    # ce fichier (à importer dans Gemini)
└── all_drive/      # TOUT ce qu'il faut uploader dans Drive (une seule fois)
    ├── README_UPLOAD.md   # procédure d'upload
    ├── ARCHIVUM/          # 18 Mo, 228 fichiers
    ├── CONTRACTS/
    ├── EXPORT_the_stormist/
    ├── TRACKING/  SHARED/
    ├── IW_CUSTOS.py  RUBICON.md  VERBUM.md
    ├── capt_targets.json  capt_videos.json
    └── liber_youtube.json # ledger de départ
```

⚠️ Gemini importe **uniquement** `SKILL.md` + `REFERENCE.md`. Le dossier `all_drive/`
est le paquet d'initialisation Drive, jamais importé dans le chat.

## Chemins Drive — source de vérité

```
MonDrive/PERTURABO/MONDES_FORGES/YOUTUBE/
├── ARCHIVUM/
│   ├── channels/
│   │   ├── registry.json                 ← les chaînes forgées (ICI)
│   │   ├── the_stormist/
│   │   ├── golden_moment/
│   │   ├── built_by_sacrifice/
│   │   └── threshold_lab/
│   ├── rules/           ← shorts_rules.md, tim_danilov_rules.md
│   ├── transcripts/     ← 205 transcripts
│   └── ledgers/         ← liber_youtube.json (ledger courant)
├── CONTRACTS/           ← 9 contrats (si présent au même niveau)
├── EXPORT_<slug>/       ← exports mode chaîne (créés par le skill)
└── EXPORT_video_NNN/    ← exports mode vidéo (créés par le skill)
```

**Les chaînes sont dans `ARCHIVUM/channels/`** : `registry.json` + un dossier par slug.
Il n'y a aucun autre emplacement.

## Sauvegardes (si Drive illisible)

| Source | Chemin |
|---|---|
| GitHub (source propre) | `gyutedy/PERTURABO` @ `pari-forge-perturabo-xs4c` |
| Local (miroir) | `D:/mes couilles/_brainstorm_repos/PERTURABO/MONDES_FORGES/YOUTUBE/` |
| Branches Codex | `codex/light-perturabo-youtube`, `codex/gemini-perturabo-youtube` |

Trois niveaux de récupération : si Gemini écrit une bêtise dans Drive, la version saine
reste sur GitHub et en local.

## Droits du skill

| Dossier | Lecture | Écriture |
|---|---|---|
| `ARCHIVUM/rules/` | ✅ | ⚠️ seulement si règle validée par l'utilisateur |
| `ARCHIVUM/transcripts/` | ✅ | ❌ |
| `ARCHIVUM/channels/` | ✅ | ✅ (registry + dossiers + performance) |
| `ARCHIVUM/ledgers/` | ✅ | ✅ (ledger courant) |
| `EXPORT_*/` | ✅ | ✅ (création par le skill) |
| `CONTRACTS/` | ✅ | ❌ |

**Gate mémoire** : toute écriture dans `registry.json` ou `performance.json` est
présentée à l'utilisateur avant exécution (`/oui`).

## Contrats (à lire dans Drive)

`anti_bullshit.md` · `iron_prompt.md` · `iron_prompt_short.md` · `system_prompt.md` ·
`tyrant_prompt.md` · `tyrant_prompt_short.md` · `shorts_doctrine.md` ·
`skeleton_checklist.json` · `skeleton_checklist_short.json`.

## Schémas

| Fichier | `schema_version` |
|---|---|
| Ledger | `perturabo.ledger.v1` |
| `eclairissement.json` | `perturabo.tyrant.v1` |
| `specimen.json` | `perturabo.specimen.v1` |
| `skeleton.json` | `perturabo.skeleton.v1` |
| `script.json` | `perturabo.script.v1` |
| `timing.json` | `perturabo.timing.v1` |
| `thumbnail_concept.json` | `perturabo.thumb.v1` |
| `niche_report.json` | `perturabo.niche.v1` |
| `channel_identity.json` | `perturabo.identity.v1` |

## Doctrine en une phrase

> *« Tu ne copies jamais les mots. Tu copies la structure. »*

## Origine

Branche `pari-forge-perturabo-xs4c` (commit `bf43fff`) du repo `gyutedy/PERTURABO`.
Aucun fichier source modifié. Version additive et autonome, sur branche dédiée
`codex/gemini-drive-perturabo`.
