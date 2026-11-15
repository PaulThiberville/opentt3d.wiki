# OpenTT3D

**Refonte graphique 3D d'OpenTTD.** Le moteur de simulation OpenTTD d'origine
(C++) tourne **headless en WebAssembly** dans le navigateur ; un frontend
**Three.js** rend le monde en 3D ; le multijoueur est **pair-à-pair** (Trystero /
WebRTC / Nostr), sans serveur de jeu ni backend à maintenir.

> OpenTT3D n'est pas un clone ni une réécriture du moteur : la simulation, les
> règles économiques, les véhicules, les villes et les industries restent ceux
> d'OpenTTD. Nous remplaçons la présentation, les interactions et le transport
> réseau.

> **v0.1.0 — Socle de base global.** Cette version valide la chaîne complète
> moteur WASM → snapshot → rendu 3D → commandes → sauvegarde → réseau P2P, avec
> une documentation et une démo publiques. Ce n'est **pas encore un MVP
> jouable** au sens produit : les entreprises par joueur, l'audio, les ponts et
> tunnels, les signaux avancés et une IA complète restent à faire. Le MVP est
> visé en v0.2.0.

## En un coup d'œil

| | |
|---|---|
| **Dépôt** | <https://github.com/PaulThiberville/opentt3d> |
| **Démo** | [Mock](https://paulthiberville.github.io/opentt3d/) · [Moteur réel OpenTTD](https://paulthiberville.github.io/opentt3d/?engine=wasm&autostart=1&size=128&quality=low) |
| **Suivi** | [Issues](https://github.com/PaulThiberville/opentt3d/issues) · [Milestones](https://github.com/PaulThiberville/opentt3d/milestones) |
| **Statut** | v0.1.0 — socle de base global (novembre 2026) |
| **Prochain jalon** | v0.2.0 — MVP jouable (entreprises par joueur, audio, gameplay) |
| **Licence** | GPL-2.0-or-later |
| **Langue** | Français (interface et documentation), code et API en anglais |

## Comment ça marche

```
┌──────────────────────── navigateur ────────────────────────┐
│  Three.js (rendu 3D)        UI tycoon (DOM/TS)             │
│        ▲                         │                         │
│        │ WorldSnapshot           │ EngineCommand           │
│        │ (5 Hz + interpolation)  ▼                         │
│  ┌──────────────────────────────────────────┐              │
│  │ OpenTTD compilé en WASM (headless)       │              │
│  │ simulation déterministe, 30 ticks/s      │              │
│  └──────────────────────────────────────────┘              │
│        ▲ commandes horodatées / hash                        │
└────────┼───────────────────────────────────────────────────┘
         │ WebRTC (Trystero) — signalisation Nostr
    autres pairs (lockstep, aucun serveur de jeu)
```

- **Moteur** : OpenTTD 15.3 épinglé, build Emscripten `OPTION_DEDICATED`, pont
  C++ exposant boot / step / snapshot / commandes / hash / sauvegarde.
- **Frontend** : Vite + TypeScript strict + Three.js, rendu low-poly stylisé,
  terrain par chunks, véhicules instanciés et interpolés.
- **Réseau** : lockstep déterministe piloté par l'hôte, commandes horodatées,
  hash périodique et resynchronisation par sauvegarde. Signalisation via relais
  Nostr publics ; aucun serveur applicatif.

## Documentation

Toute la documentation vit **exclusivement dans ce wiki** :

- [Premiers pas](Premiers-pas) · [Jouer](Jouer) · [Multijoueur](Multijoueur) ·
  [FAQ](FAQ) · [Dépannage](Depannage)
- [Direction artistique](Direction-artistique) — vision, piliers, palette, capture signature. · [Release v0.1.0](Release-v0.1.0)
- [Architecture](Architecture) — vue d'ensemble, flux de données, budgets.
- [Protocole moteur](Protocole) — contrat snapshot/commandes versionné.
- [Moteur WASM](Moteur-WASM) — build OpenTTD, pont C++, déterminisme.
- [Frontend 3D](Frontend-3D) — rendu, direction artistique, UI.
- [Réseau P2P](Reseau-P2P) — transport, lobby, lockstep, reprise.
- [Roadmap](Roadmap) — jalons M0 → M5.
- [Release](Release) — périmètre, checklist et procédure de publication.
- [Développement](Developpement) — installer, lancer, tester, déployer.
- [Décisions](Decisions) — journal des ADR.
- [Agents](Agents) — protocole de travail des agents (worktrees, vagues, PR).
- [Journal](Journal) — avancement daté.
- [Glossaire](Glossaire) · [Licence et crédits](Licence-et-credits)

## État actuel

- [x] Dépôt, CI (lint/format/typecheck/tests/build), déploiement Pages.
- [x] Socle Vite + TypeScript + Three.js + Vitest.
- [x] Contrat de protocole moteur ↔ frontend v1.
- [x] Backlog et jalons M0 → M5.
- [x] Rendu 3D d'un monde mock : terrain, eau, villes, végétation, véhicules,
      caméra, picking et HUD (PR #50).
- [x] Réseau P2P : transport, lockstep, lobby, annuaire Nostr (PR #49, #51).
- [x] Spike moteur OpenTTD WASM headless : boot, newgame, 10 000 ticks
      déterministes, snapshot carte binaire + entités (PR #58, #65).
- [x] Industries, cycle jour/nuit, écrans et HUD tycoon (PR #66, #67).
- [x] Moteur OpenTTD réel branché sur le rendu, artefacts hébergés et
      accessibles sur Pages via `?engine=wasm` (PR #70, #71, #72).
- [x] Configuration de partie (climat, année, difficulté) et entreprises IA
      avec véhicules/gares (PR #75, #76).
- [x] UI multijoueur : lobby, invitations, lockstep local à deux onglets
      (mock, PR #74).
- [x] Outils de construction routes/rails : fantôme, coût, validation, Ctrl+Z
      (PR #79).
- [x] Commandes réelles OpenTTD : routes/rails/gares/dépôts/signaux, véhicules
      et résultats d'erreur dans l'UI (PR #80–#82).
- [x] Gares, dépôts et signaux dans l'UI (PR #84).
- [x] Sauvegarde/chargement mémoire du moteur, branché au pilote (PR #85/#86).
- [x] Achat, gestion et ordres de véhicules dans l'UI mock (PR #89).
- [x] Dépôts réels dans le snapshot et l'UI, achat par `depotId` (PR #94/#96).
- [x] Sauvegardes locales IndexedDB, autosave, export/import (PR #95).
- [x] Join en cours de partie et transfert de sauvegarde côté réseau (PR #88).
- [x] Lockstep réseau avec le moteur WASM réel (PR #98).
- [x] UI de join en cours (#92).
- [x] Audio procédural WebAudio (PR #109).
- [x] Bâtiments, gares, dépôts et industries détaillés en Three.js (PR #111).
- [x] Desktop Electron sécurisé et packaging (PR #110).
- [x] Routes et voies ferrées en géométrie 3D (PR #123).
- [ ] Terrain lissé par skin (#122), post-processing (#116), matières (#117), PWA/E2E/perf.
- [ ] Release v0.1.

![Aperçu du HUD et du monde 3D mock](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F31%2F2026%2F11%2Fui-game-1280-54d93dcc.png?alt=media&token=ac57b345-185e-4e4a-9372-57d9fed9d337)

Voir [Journal](Journal) pour le détail daté.
