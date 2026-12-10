# REFERENCE — PERTURABO / YOUTUBE LIGHT (skill racine)

## Pourquoi ce fichier existe

Quand Gemini importe un **dossier-skill**, il lit `SKILL.md` et `REFERENCE.md`
**à la racine du dossier**. Sans ces deux fichiers, le skill racine n'est pas reconnu.
Ici ils servent de **point d'entrée général** vers les 12 sous-frégates.

## Arborescence

```
PERTURABO_YOUTUBE_LIGHT/
├── SKILL.md              ← point d'entrée (lu en premier par Gemini)
├── REFERENCE.md          ← ce fichier (contrats, schémas, index)
├── CODEX.md              ← rituel + §7 ARCHIVUM embarquée
├── check_codex.py        ← gardien DoD
├── MRM_CUSTOS.py         ← gardien de transit
├── CODEX_RITES/          ← 01_RECENSEMENT, 02_DECOUPE
├── TRACKING/CODEX_LOG.md
├── references/           ← ARCHIVUM + CONTRACTS + LEDGER (copie exacte)
├── F00_MASTER_OF_WATCH/  ← pilotage + 4 portes
├── F01_SENTINEL/ ... F06_IDENTITY_FORGE/  ← format LONG
├── TYRANT/               ← oracle (Porte 1)
└── S01_SENTINEL/ ... S04_HERALD/          ← format SHORT
```

## ARCHIVUM embarquée (racine + chaque sous-frégate)

| Chemin | Contenu |
|---|---|
| `references/ARCHIVUM/rules/` | `shorts_rules.md`, `tim_danilov_rules.md` |
| `references/ARCHIVUM/transcripts/` | **205 transcripts** (MoneyBoyMaxx, Tim Danilov, Rom, vidIQ…) |
| `references/ARCHIVUM/channels/` | `registry.json` + `the_stormist`, `golden_moment`, `built_by_sacrifice`, `threshold_lab` |
| `references/CONTRACTS/` | 9 contrats : `anti_bullshit.md`, `iron_prompt.md`, `iron_prompt_short.md`, `shorts_doctrine.md`, `skeleton_checklist.json`, `skeleton_checklist_short.json`, `system_prompt.md`, `tyrant_prompt.md`, `tyrant_prompt_short.md` |
| `references/LEDGER/liber_modele.json` | schéma du Grand Company Ledger |

Chaque sous-frégate possède sa **copie exacte** dans `<skill>-gemini/references/`.
Gemini peut embarquer des dossiers avec JSON et PNG ; sa limite est l'exécution de code.

## Les 5 questions du TYRANT (Porte 1)

1. **Le Territoire** — taille, audience, monétisation
2. **Le Démon** — qui domine, avantage, arme secrète, vulnérabilité
3. **L'Adjacent** — 5-10 territoires où le concept n'existe pas
4. **L'Automatisabilité** — score 1-10
5. **Le Chemin recommandé** — `attaque_directe` ou `ocean_bleu`

## Contrats de données (schema_version)

| Frégate | Schéma de sortie |
|---|---|
| F01 / S01 | `omnis.cutlist.v1` → ici `specimen.json` (`perturabo.long.v1`) |
| F02 / S02 | `skeleton.json` (`perturabo.long.v1` / `perturabo.short.v1`) |
| F03 / S03 | `script.json`, `timing.json`, `metadata.txt` |
| F04 / S04 | `thumbnail_concept.json` + PNG |
| F05 | `niche_report.json` |
| F06 | `channel_identity.json` + registry |
| TYRANT | `eclairissement.json` |
| ORCHESTRATOR | `liber_youtube.json` (ledger) |

## Règles de filtrage — `anti_bullshit.md`

| Règle | Énoncé |
|---|---|
| 1 | Exception isolée ≠ règle (ignore la chance) |
| 2 | Contradiction = contextualisation (pas de choix de camp) |
| 3 | Opinion ≠ donnée (la règle doit être testable) |
| 4 | Récurrence minimale : ≥ 2 créateurs différents |

## Doctrine de l'IRON

> *« Le fer ne questionne pas la forge. Il prend la forme du moule.
> Le squelette est le moule. La niche est le métal. Tu es le fer. »*

1. Fidélité au squelette (le moule est la loi).
2. **Originalité du contenu : jamais les mots, toujours la structure.**
3. Mémoire Impériale : l'ARCHIVUM prime sur toute instruction.
4. Anti-bullshit sur ses propres suggestions.
5. Format JSON strict par frégate.

Interdits : décision stratégique (TYRANT), validation de territoire (TYRANT),
publication (Warsmith Porte 4), modification des portes du ledger.

## Où sont les chaînes forgées

- **Vives** : `ARCHIVUM/channels/<slug>/` (registry + identité + logo/banner/performance).
- **Export livrable** : `EXPORT_the_stormist/CHAÎNE/` et `VIDÉO_001/`.

Rien n'a été déplacé : le monde d'origine est intact sur `pari-forge-perturabo-xs4c`.

## Vérification

`python check_codex.py .` → DoD (nomenclature, SKILL/REFERENCE, IN/OUT/CODEBASE,
sous-frégate Gemini, schema_version, secrets, F00, log).

## Dette / décisions

- Copie intégrale de l'ARCHIVUM (pas de digest) : 12 × 18 Mo.
- Aucun code modifié dans le monde source.
- LONG/SHORT strictement séparés.
- Ce `SKILL.md` + `REFERENCE.md` racine manquaient : ajoutés pour l'import Gemini.
