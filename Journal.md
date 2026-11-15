# Journal

Avancement daté du projet. Le détail opérationnel vit dans les issues ; cette
page garde la mémoire des décisions et des jalons.

## 2026-11-15 — Fondations et vague 1

### Fait

- Dépôt initialisé : `main` (production) et `develop` (staging).
- Socle Vite 8 + TypeScript strict + Three.js + Vitest ; build et typecheck
  verts.
- CI GitHub Actions (typecheck, tests, build) et workflow de déploiement Pages.
- Licence GPL-2.0-or-later, README pointeur vers le wiki.
- Contrat de protocole moteur ↔ frontend v1 (`src/engine/protocol.ts`) :
  snapshot carte + entités, commandes, erreurs, versionnement.
- Backlog : 47 issues, 6 milestones (M0 → M5), labels de priorité et de
  domaine.
- Wiki : accueil, architecture, protocole, moteur, frontend, réseau, roadmap,
  développement, ADR, agents, journal, glossaire, licence.

### Décisions

- ADR-0001 à ADR-0008 : TypeScript/Vitest, fork par patches, driver web
  headless, snapshots 5 Hz, lockstep, GPL, wiki unique, signalisation Nostr.

### Qualité et déploiement

- Pages activé et premier déploiement vert :
  <https://paulthiberville.github.io/opentt3d/>.
- ESLint 10 + Prettier + tests d'invariants du protocole (PR #48) ; TypeScript
  fixé en 6.0.3 pour compatibilité typescript-eslint.
- M0 terminé.

### Vague 1 (agents en parallèle, worktrees isolés)

| Agent | Branche | Issues | Mission |
|---|---|---|---|
| Moteur | `feat/8-openttd-wasm-spike` | #8, #9, #10 | build Emscripten dédié, driver web, pont, harness Node |
| Frontend | `feat/16-frontend-3d-core` | #16, #17, #19, #21 | scène Three.js, terrain, véhicules, caméra, mock |
| Réseau | `feat/35-net-transport-lockstep` | #35, #37 | transport Trystero/local/mémoire, session lockstep, tests |

**Réseau — livré et mergé (PR #49)** : transport mémoire/local/Trystero,
messages versionnés, lockstep hôte-séquencé avec input delay, ACK, hashes,
pause sur retard, resync par sauvegarde chunkée, départ de pair et migration
d'hôte de base. 32 tests verts. Restent l'intégration du moteur réel, l'input
delay adaptatif et l'arbitrage des partitions (#39).

**Frontend — livré et mergé (PR #50)** : monde mock déterministe 256×256,
terrain en chunks avec eau, villes, végétation, 40 véhicules interpolés,
caméra tycoon, picking, HUD et écran d'erreur WebGL. 81 tests frontend.
Aperçu :
![Vue carte](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F16%2F2026%2F11%2Fopentt3d-01-overview-b96e8a5a.png?alt=media&token=291c2b81-5af0-4f9a-b175-8fc0005cdf0a)

**Lobby et annuaire — livrés et mergés (PR #51)** : lobby hôte-autoritaire
(slots, couleurs, prêt, chat, IA, réglages, start, kick), annuaire NIP-78 avec
heartbeat/TTL/tombstone, invitations et `quickMatch`. 30 tests.

L'intégration combinée sur `develop` passe **142 tests**, lint, format,
typecheck et build.

### Publication et règles d'infrastructure

- `develop` promu sur `main` (PR #52) : l'aperçu 3D est en ligne sur
  <https://paulthiberville.github.io/opentt3d/> et vérifié en Chrome headless
  (scène rendue, ~39 fps en rendu logiciel).
- Politique de cache GitHub Actions : **1 heure maximum**, appliquée par le
  workflow `cache-cleanup` (PR #53, correctif #55), pour préserver le quota du
  propriétaire. Purge manuelle vérifiée (workflow vert).

### En cours

- Spike moteur OpenTTD 15.3 → WebAssembly headless (agent moteur, build Docker
  long). Objectif : boot, newgame, step, hash, snapshot minimal et harness Node.

### Risques suivis

- Support Emscripten du build `OPTION_DEDICATED` : spikes en cours, patches
  minimaux prévus.
- Build à froid long (~30 min) : cache Docker et CI dédiée à venir.
- Déterminisme inter-navigateurs : à valider dès que le pont expose un hash.
- Mémoire WASM : snapshots copiés, plafonds, worker prévu en M2.

### Prochaines étapes

1. Relire et merger la vague 1 sur `develop`.
2. Valider le spike moteur et figer les commandes de build dans le wiki.
3. Vague 2 : snapshot réel → rendu, commandes de construction, HUD.
4. Brancher le lockstep sur le moteur réel et mesurer les hashes.
