# F00_MASTER_OF_WATCH — REFERENCE (DEV)

## Format du siège

Le `liber_youtube.json` porte `mode: "video" | "channel"` et `format: "LONG" | "SHORT"`.
Le bot lit ce champ avant chaque `/run` :

| format | frégates autorisées |
|---|---|
| `LONG` | F01_SENTINEL, F02_BREACHER, F03_FORGEWARD, F04_HERALD, F05_GRAND_COMPASS, F06_IDENTITY_FORGE, TYRANT |
| `SHORT` | S01_SENTINEL, S02_BREACHER, S03_FORGEWARD, S04_HERALD |

Toute tentative de lancer une frégate du mauvais format = refus + message explicite.

## ORCHESTRATOR — les portes

```
ORDRE_PORTES = [PORTE_1_BRIEF, PORTE_2_SPECIMEN, PORTE_3_BLUEPRINT, PORTE_4_ARTEFACT]
```

`ouvrir_porte()` / `valider_porte()` / `rejeter_porte()` / `porte_suivante()`
sont dans `ORCHESTRATOR/CODEBASE/gates.py`. Le bot ne fait que les appeler.

## Ledger

`liber_youtube.json` = mémoire nomade. Chaque frégate y écrit :
`status`, `output_path`, `*_hash`, `gates`.

Le bot n'écrit jamais directement dans un `OUT/` de frégate : il passe par l'ORCHESTRATOR.

## Secrets

- Secret Modal : `perturabo-telegram`
- Dict Modal : `perturabo-config`
- Aucune valeur dans le code.
