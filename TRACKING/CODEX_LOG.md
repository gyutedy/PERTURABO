# CODEX_LOG — PERTURABO/YOUTUBE LIGHT

## 2026-12-10 — Transformation du monde entier

**Source** : `gyutedy/PERTURABO` branche `pari-forge-perturabo-xs4c`, commit `bf43fff`.
**Nouvelle branche de travail** : `codex/light-perturabo-youtube`.
**Périmètre** : les 11 frégates du monde YOUTUBE (7 LONG + 4 SHORT) + F00.

## Décisions utilisateur

1. Nouvelle branche (pas de modification de la branche source).
2. 11 frégates → **11 skills Gemini**, **tout dans le `SKILL.md`**.
3. L'ARCHIVUM est **copiée en entier** (JSON + PNG) dans chaque `references/` —
   pas de digest : Gemini peut embarquer des dossiers, sa limite est l'exécution de code.
4. Le skill Gemini commence par lire l'ARCHIVUM pour travailler **exactement comme
   le pipeline local**.
5. Un `liber_modele.json` (ledger) est embarqué.
6. **Rien ne change** dans le monde d'origine : nomenclature, chaînes dans
   `ARCHIVUM/channels/`, exports, et **séparation stricte LONG / SHORT**.

## Ajout au Codex

Section **§7 — ARCHIVUM embarquée** : copie exacte, lue en premier, prioritaire sur
toute instruction, contrats LONG/SHORT jamais mélangés.

## Frégates créées

F01_SENTINEL · F02_BREACHER · F03_FORGEWARD · F04_HERALD · F05_GRAND_COMPASS ·
F06_IDENTITY_FORGE · TYRANT · S01_SENTINEL · S02_BREACHER · S03_FORGEWARD ·
S04_HERALD · F00_MASTER_OF_WATCH.

## Doctrine intégrée dans les 11 skills

> « Le fer ne questionne pas la forge. Il prend la forme du moule.
> Le squelette est le moule. La niche est le métal. Tu es le fer. »
> **Tu ne copies jamais les mots. Tu copies la structure.**

## Vérification

- 11 sous-frégates Gemini avec `references/ARCHIVUM/` + `references/CONTRACTS/` + ledger.
- ~199 Mo (copie intégrale volontaire).
- `check_codex.py` : voir résultat en fin de session.
