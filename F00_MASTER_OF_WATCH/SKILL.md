---
name: f00-master-of-watch
description: Frégate de contrôle du monde PERTURABO/YOUTUBE. Pilote les 11 frégates (F01-F06, TYRANT, S01-S04) depuis Telegram, en respectant les 4 portes du siège et la séparation stricte LONG / SHORT.
---

# F00_MASTER_OF_WATCH — Le veilleur du siège

Une seule frégate de contrôle pour ce monde. Elle pilote les frégates **une par une**,
à travers les **quatre portes** de l'ORCHESTRATOR.

## Les 4 portes (jamais sautées)

| Porte | Nom | Décision humaine |
|---|---|---|
| **1** | `PORTE_1_BRIEF` | valider l'éclairissement du TYRANT |
| **2** | `PORTE_2_SPECIMEN` | valider le spécimen + le squelette |
| **3** | `PORTE_3_BLUEPRINT` | valider le script + la miniature + la niche |
| **4** | `PORTE_4_ARTEFACT` | décider de publier (Warsmith uniquement) |

## Commandes

| Commande | Action |
|---|---|
| `/siege <url> <LONG\|SHORT>` | démarrer un siège (ORCHESTRATOR `--mode video`) |
| `/tyrant` | lancer le TYRANT (Porte 1) |
| `/run F0X` | lancer une frégate (F01→F06 ou S01→S04) |
| `/gate 1..4` | présenter la porte courante |
| `/oui` / `/non` | valider / rejeter (ORCHESTRATOR `valider_porte` / `rejeter_porte`) |
| `/ledger` | afficher le `liber_youtube.json` courant |
| `/statut` | état du siège et des 11 frégates |
| `/deploy` | GitHub Actions → Modal |

## ⚠️ Règle absolue

**LONG et SHORT ne se mélangent jamais.**
- `/siege ... LONG` → F01…F06 + TYRANT + contrats `*_prompt.md` / `skeleton_checklist.json`.
- `/siege ... SHORT` → S01…S04 + contrats `*_prompt_short.md` / `skeleton_checklist_short.json` / `shorts_doctrine.md`.

Le bot refuse tout `/run F0X` si le format du siège ne correspond pas.

## secrets

Nom dédié à ce monde : secret Modal `perturabo-telegram`. Jamais partagé,
jamais écrit dans le code.
