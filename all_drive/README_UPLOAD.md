# À UPLOADER DANS GOOGLE DRIVE — une seule fois

Ce dossier `all_drive/` contient **tout ce que le skill PERTURABO/YOUTUBE DRIVE va lire
et écrire**. Gemini n'importe **que** `SKILL.md` + `REFERENCE.md` (à la racine),
pas ce dossier.

## Procédure

1. Ouvre Google Drive.
2. Va dans `MonDrive/PERTURABO/MONDES_FORGES/YOUTUBE/`.
3. **Glisse tout le contenu de `all_drive/` dans ce dossier** (pas le dossier `all_drive`
   lui-même — son contenu).
4. Résultat attendu :

```
MonDrive/PERTURABO/MONDES_FORGES/YOUTUBE/
├── ARCHIVUM/               ← 18 Mo, 228 fichiers (dont channels/ et rules/)
├── CONTRACTS/              ← 9 contrats
├── EXPORT_the_stormist/    ← l'export déjà fait (référence)
├── TRACKING/
├── SHARED/
├── IW_CUSTOS.py
├── RUBICON.md
├── VERBUM.md
├── capt_targets.json
├── capt_videos.json
└── liber_youtube.json      ← LE ledger de départ
```

5. Vérifie que `ARCHIVUM/channels/registry.json` est bien là : c'est la mémoire des chaînes.

## Ce que le skill fera ensuite

| Action | Écriture dans Drive |
|---|---|
| Nouveau siège | `ARCHIVUM/ledgers/liber_youtube.json` (ou racine) |
| Porte validée | idem + horodatage |
| Chaîne forgée | `ARCHIVUM/channels/<slug>/` + `registry.json` + `performance.json` |
| Vidéo forgée | `videos_count` + `performance.json` + ledger |
| Export | `EXPORT_<slug>/` ou `EXPORT_video_NNN/` (au même niveau que `ARCHIVUM/`) |

⚠️ **Une chaîne n'existe que si elle est dans `registry.json` ET dans son dossier.**

## Sauvegardes

Si Drive est illisible : GitHub `gyutedy/PERTURABO` @ `pari-forge-perturabo-xs4c`
et local `D:/mes couilles/_brainstorm_repos/PERTURABO/MONDES_FORGES/YOUTUBE/`.

## Pourquoi ce dossier existe

Le skill ne peut pas embarquer 20 Mo (Gemini le refuse). Il contient donc seulement
les instructions, et **lit/écrit la vraie mémoire dans Drive**. `all_drive/` est le
paquet d'initialisation — une fois uploadé, le skill travaille sur la copie vivante.
