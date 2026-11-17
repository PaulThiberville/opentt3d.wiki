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

### Moteur WASM — livré (PR #58)

- OpenTTD 15.3 + OpenGFX 8.0 compilés en WASM headless avec emsdk 3.1.57.
- Driver web non bloquant, pont `ottd_boot/new_game/step/hash/snapshot/shutdown`.
- Carte 128×128 générée, 2 000 ticks en 16 ms, 10 000 ticks en 40 ms, 32 Mio.
- Déterminisme vérifié : hash `0xd60509d5b2eb3fe1` identique sur deux instances.
- Limites : snapshot carte encore minimal, pas de config de partie, commandes ni
  save/load ; Docker Hub bloqué, build validé en emsdk natif.

### Vague 3 — rendu et UI (PR #66, #67)

- Industries : 9 archétypes low-poly, emprise par flood fill, fumée, LOD,
  +6 draw calls / +874 triangles.
- Cycle jour/nuit : soleil/lune/étoiles, ciel et brume, départ 07:12, émission
  nocturne des réseaux et véhicules, fenêtres de ville ; +2 draw calls la nuit.
- UI : menu, nouvelle partie, chargement, réglages, pause, fin de partie,
  HUD tycoon, minimap interactive, news, panneau sélection, barre d'outils.
- Intégration `main.ts` : `timeOfDay` reporté dans `GameSession` après rebase.
- 214 tests, lint/format/typecheck/build verts ; `develop` promu sur `main`.

### Moteur réel branché (PR #70, #71, #72)

- `loadEngine` + `WasmEngine` + décodeur OTM1 + mapping JSON : le frontend lit
  le vrai moteur OpenTTD sans changement du rendu.
- `?engine=wasm` (mock par défaut), tailles 128/256/512, badge moteur,
  avertissements ciblés, erreurs de chargement claires.
- 256 tests, dont une intégration Node réelle boot/newgame/snapshot/step.
- Artefacts publiés dans la release `engine-latest` ; Pages les télécharge avant
  build. Le moteur réel est accessible en ligne :
  <https://paulthiberville.github.io/opentt3d/?engine=wasm&autostart=1&size=128&quality=low>.
- Performances navigateur (SwiftShader) : snapshot 0,44 ms (128) / 1,6 ms (256),
  `step(30)` 0,3 / 0,7 ms, 32 Mio.

### Configuration et IA (PR #75, #76)

- `ottd_new_game_ex` applique climat, année, difficulté, IA, villes/industries
  (cibles) et nom de partie ; validation stricte, code 4/5.
- IA minimale déterministe : 2 gares routières, route, dépôt, 2 bus.
- Scénario 128×128, 2 IA, 5 000 ticks : 3 entreprises, 4 gares, 4 véhicules,
  hash `0x36df13b20b5dd44c`.
- Hook d'erreurs fatales (patch 0003), warnings du snapshot remontés au loader.
- Le loader transmet la configuration ; l'écran Nouvelle partie n'affiche plus
  l'avertissement obsolète.

### Multijoueur UI et lockstep local (PR #74)

- Menu « Multijoueur », création/rejoindre un salon, annuaire local, deep link
  `?room=CODE&host=ID`, mode `?net=local`.
- Salon complet (slots, couleurs, prêt, IA, chat, invitation) et écran de
  déconnexion.
- `GameSession` réseau : même seed, ticks via `NetSession`, alpha réseau, HUD
  « Hôte · tick · joueurs · resync », pause/vitesse verrouillées.
- Deux onglets validés avec hashes identiques ; 276 tests.
- Limites : mock uniquement, pas de join en cours ni de reconnexion (#38/#39).

### Outils de construction (PR #79)

- Routes et rails : clic/drag en L, fantôme vert/rouge, coût, validation.
- `buildRules` partagé, `Game.issueCommand` (solo ou réseau), mock routes/rails/
  démolition avec trésorerie et carte mises à jour.
- Ctrl+Z, Échap, clic droit pendant le drag ; caméra et sélection préservées.
- 309 tests à la livraison ; gares/dépôts/signaux (#28) et véhicules (#29)
  restent à faire.

### Commandes réelles et construction (PR #80–#82)

- `ottd_command` : routes/rails (droit ou L), gares rail multi-tuiles, gares
  routières passage, dépôts, signaux bloc, démolition atomique.
- Véhicules : buy/sell/start/stop/order. Ponts/tunnels/refit non supportés.
- Résultats JSON français (codes 0–8), erreurs sans modification d'état.
- Correctif RAII (`AutoRestoreBackup`) : plus de warning de backup non restauré,
  test de non-régression dans les harness.
- Scénario : 2 gares, 2 véhicules, trésorerie 100000 → 83574, hash
  `0x4dbe391a6aab7912`.
- Loader : exécution des commandes et news de résultat ; test d'intégration réel
  de construction d'une route.
- UI : routes/rails avec fantôme/coût/Ctrl+Z (PR #79).
- Validation bout en bout sur la démo publique : outil Routes → drag → moteur
  OpenTTD réel → route de 37 tuiles, **6 453 £** débités, news « Route
  construite sur 37 tuiles ».

### Sauvegarde et chargement mémoire (#61)

- `ottd_save_size` / `ottd_save` / `ottd_load` exposés par le pont, sur le
  chemin officiel `SaveWithFilter`/`LoadWithFilter` (filtres mémoire, pas de
  MEMFS).
- Conteneur `OT3S` v1 : en-tête 32 octets (magie, tailles, tick, FNV-1a 64),
  métadonnées du pont (configuration, avertissements), puis `.sav` OpenTTD
  standard compressé.
- Restauration transactionnelle : un `.sav` refusé par OpenTTD recharge l'état
  précédent ; une sauvegarde tronquée/corrompue est refusée avant tout accès.
- Aller-retour vérifié : seed 42, 128×128, 200 ticks, hash
  `0xd23f6a173accdd2d` conservé ; 1 000 ticks identiques sur les deux
  instances. Après commandes route/rail : hash `0xf54980769ea7b599`.
- Les deux IA reprennent sans reconstruire : hash identique après 500 ticks.
  `engine/ai/opentt3d` persiste son drapeau `built` via `Save`/`Load`.
- Mesures : 31 Kio / 13 ms / 40 ms (128²), 328 Kio / 92 ms / 70 ms (512²).
- `engine/scripts/save.mjs` (`npm run engine:test:save`) couvre l'aller-retour,
  les commandes et les refus ; smoke, commandes et snapshot inchangés.
- M1 est clos : moteur déterministe, configurable, pilotable, snapshotable,
  sauvegardable et branché au rendu. Les suivis #12 (rejeu) et #69 (delta) sont
  des améliorations.

### Gares, dépôts et signaux (PR #84)

- Gares rail multi-tuiles (quais/longueur/orientation/passage), gare routière,
  dépôts route/rail, signaux bloc.
- Barre d'options, rotation R, fantômes multi-tuiles, `SignalLayer`.
- Mock déterministe aligné sur le pont ; 341 tests.
- Restent : modèles 3D dédiés, état réel des signaux, ponts/tunnels.

### Join en cours et véhicules (PR #88, #89)

- Réseau : canaux join-request/accept/chunk/ready/reject, `admitPeer`/
  `requestJoin`, pause globale, chunks 32 Kio, hash et reprise. 9 scénarios,
  `desyncs = 0`.
- UI véhicules : panneaux dépôt/véhicule, achat/vente/démarrage, éditeur de
  tournée, mock déterministe, `DepotLayer`. 376 tests.
- Limite : dépôts réels non exposés par le snapshot (#90) ; UI de join à
  brancher.

### Dépôts réels (PR #94)

- Snapshot `depots[]` : id de pool stable, company, kind road/rail, tuile,
  direction 0..3, 1×1 ; `counts.depots`.
- `vehicle.buy` accepte `depotId` (prioritaire) ou `depot {x,y}` ;
  `vehicle.order` valide les ids de dépôt. Erreurs `UNKNOWN_DEPOT`,
  `WRONG_OWNER`, `WRONG_DEPOT_TYPE` sans mutation.
- Scénario : 2 dépôts, 3 véhicules, hash `0xd92119299eee8941` ; save/load
  conserve les dépôts.
- Reste : brancher l'UI sur `snapshot.depots` et retirer l'encodage mock.

### Sauvegardes locales et dépôts UI (PR #95, #96)

- Sauvegardes IndexedDB : slots, autosave 3, export/import `.ot3s`/`.json`,
  écran Charger, reprise exacte WASM (tick/hash).
- Dépôts réels consommés par l'UI : `DepotSnapshot`, panneau par id, achat
  `depotId`, `DepotLayer` par snapshot.
- 416 tests avec artefacts ; intégration réelle route+dépôt+bus.

### Lockstep réseau WASM (PR #98)

- Runner WASM synchrone, saveSync/loadSync, engineBuild, config/seed figés,
  resync par sauvegarde.
- 2 pairs, 500 ticks, IA, routes par les deux, cartes identiques, zéro désync.
- Limite : entreprise partagée (#99), UI de join (#92), E2E (#40).

### Join tardif UI (PR #101)

- Panneau hôte « Retardataires », écran client « Rejoindre la partie en cours »,
  overlay de progression, prepared join.
- 3 pairs mock synchronisés, 0 désync ; timeouts 60/90 s pour le WASM.
- 435 tests avec artefacts.
- Limites : compression/rejoin, entreprise partagée (#99), Trystero (#40).

### Documentation utilisateur

Pages Premiers pas, Jouer, Multijoueur, FAQ et Dépannage ajoutées. Elles
couvrent la démo, les contrôles, la construction, les sauvegardes, le join
tardif et les limites connues.

### Assets 3D en code Three.js (vague #103–#108)

- Constat : le prototype utilise des primitives procédurales (boîtes fusionnées).
- Décision : **aucun Blender/GLB** ; les modèles sont construits directement en
  code Three.js (extrusions, cylindres, biseaux, formes, matériaux).
- Premier lot : véhicules (bus, camion, train, bateau, avion), bâtiments de ville,
  gares et dépôts ; industries et LOD ensuite.
- Intégration : `src/render/models/`, cache, couleur d'entreprise, instancing,
  budgets de triangles et tests de déterminisme.

### Audio procédural (PR #109)

- `AudioEngine` WebAudio : bus, mute, unlock, suspension, dispose ; sons UI,
  construction, véhicules, argent, alertes ; ambiances vent/eau/oiseaux/grillons.
- Spatialisation des passages, réglages persistés, bouton mute HUD.
- 31 tests audio ; 459 tests au total.
- Limites : silence avant geste, Safari best effort, pas de Doppler.

### Desktop Electron (PR #110)

- Enveloppe sécurisée `app://opentt3d`, sandbox, CSP WASM, preload minimal.
- Packaging DMG/ZIP macOS, NSIS/ZIP Windows, AppImage Linux ; icônes générées.
- Workflow manuel, artefacts 1 jour, engine-latest requis.
- 498 tests ; artefacts locaux produits et DMG vérifié.
- Limites : non notarié/non signé, pas d'auto-update, Windows/Linux non exécutés.

### Bâtiments et industries Three.js (PR #111)

- 5 archétypes de ville × 3 variantes × 3 LOD, gares halles+quais, dépôts
  corps+livrée, 8 industries détaillées.
- Fenêtres nocturnes `aWindow`, LOD distance, 31 draw calls sur scène de
  référence.
- 482 tests sur la branche, captures avant/après.

### Voies 3D (PR #123)

- `TrackLayer` : routes asphalte/bordures/marquages, rails ballast/traverses/
  rails, courbes et croisements, LOD, anti z-fighting.
- Captures jour route/rail, 549 tests.
- Restent aiguillages avancés/ponts/tunnels.

### Performance rendu (#24)

- Harnais `scripts/perf.mjs` (CDP natif, Chrome headless) : 9 scénarios,
  budgets, JSON et captures ; `npm run perf`.
- Mesures Apple M4 / ANGLE Metal : 60 fps de 128 à 512 en low/medium/high,
  aucun pic > 25 ms en déplacement, 300 véhicules en 7 draw calls, GPU stable
  sur 5 min (+0,17 Mo en mock).
- Budgets statiques `tests/perf.budget.test.ts` (2 triangles/tuile, lots
  fusionnés, LOD, snapshot/step) ; 23 tests dédiés.
- Fuite GPU WASM identifiée (`aPhase`, ~20 Mo en 2 min) ; carte WASM complète
  à 5 Hz, signature CityLayer, dispose InstancedMesh, culling arbres, audio au
  premier geste à corriger.
- Détail : [[Performance-rendu]].

### Cycle jour/nuit lisible (#129)

- L'heure visuelle est découplée de `economy.dayFraction` : elle avance au
  temps réel, **2 minutes par journée complète** par défaut, et se fige avec
  la pause.
- Le cycle est désactivable (heure bloquée à midi) et sa durée est réglable de
  30 à 900 s dans **Préférences**, avec persistance locale.
- L'ambiance audio (oiseaux/grillons) suit désormais l'heure visuelle et non
  plus le calendrier moteur.
- Vérifié en Chrome : +0,0083 de phase par seconde, phase figée à 0,5 quand
  désactivé. 610 tests verts.

### Menu vivant et modales floutées (#131)

- Simulation mock autonome derrière le menu principal, dans un canvas WebGL
  dédié : villes, industries, bus, trains et avions animent l'accueil.
- Menu en colonne à gauche, scène à droite, badge « Simulation en direct ».
- Modales posées sur un voile sombre avec flou d'arrière-plan.
- La démo s'arrête au démarrage d'une partie et redémarre au retour au menu ;
  contexte libéré, `prefers-reduced-motion` respecté, qualité medium max.
- 636 tests, parcours menu → partie → menu vérifié dans Chrome.

### Vague 2 rendu et jeu (#118–#121, #39, #99, #42, #40, #44)

- Terrain reverdi (palette linéaire), eau par profondeur, écume et falaises
  par shading, micro-relief ; passe de tonalité pour éviter le vert néon.
- Atmosphère : ciel, nuages, oiseaux, papillons, halos nocturnes, fumée,
  vapeur, poussière, météo optionnelle ; 0 particule en low.
- Intro cinématique de 4 s et mode photo (P) avec capture PNG.
- UI verre, i18n FR/EN, accessibilité, responsive et zoom 200 %.
- Réseau : heartbeat, pause coopérative, migration d'hôte, relais, stats HUD.
- Une entreprise OpenTTD par joueur ; PWA installable et hors ligne ; E2E
  6 scénarios (dont WASM) verts.
- Moteur WASM reconstruit en natif avec liblzma et le pont multi-entreprises ;
  smoke 10 000 ticks, commandes et sauvegardes validés.
- Version `1.0.0` ; préparation de la promotion `develop` → `main`.

### Vague v1.5 — infrastructures et correctifs visuels

- Ponts et tunnels routes/rails, terrassement, arbres, canaux, écluses,
  aqueducs, passages à niveau ; pont C++ et rendu 3D.
- Signaux block/path/entrée/sortie/combiné, types de rail, électrification,
  caténaires et conversion.
- Refit cargo, ordres avancés (plein chargement, transfert, conditionnels,
  saut, clone), horaires et autostart.
- Économie : prêts, faillite, inflation, autorité locale, subventions, cargos.
- Rapports finances/véhicules/statistiques ; sélecteur de moteur.
- Correctifs propriétaire : eau sous le terrain (#176), raccords de route
  (#181), bâtiments variés et mobilier urbain (#177/#178), poussière discrète
  (#179), vignettes véhicules au dépôt (#180), décor hors-limites (#174).
- Moteur WASM reconstruit avec le pont étendu ; 1 090 tests, 8 scénarios E2E,
  budgets perf verts après ajustement du mobilier urbain.
- Restent pour finir v1.5 : fiabilité/pannes, groupes, IA concurrentes,
  désastres, mobile/desktop Windows-Linux, i18n réseau.

### En cours / prochaines étapes

- Moteur : rejeu (#12), delta carte (#69), ponts/tunnels/refit si besoin.
- UI : sauvegardes locales et chargement (#32), gestion des véhicules (#29),
  panneaux villes/industries (#30).
- Réseau : join en cours + transfert de sauvegarde (#38), reconnexion (#39),
  E2E (#40), puis lockstep sur le moteur WASM.
- Rendu : valider 60 fps sur GPU et la stabilité mémoire (#24).

### Risques suivis

- Build moteur en CI : Docker Hub instable, durée ~30 min, cache ≤ 1 h (#59).
- Snapshot carte complet : budget tenu (< 1 ms), delta optionnel (#69).
- Erreurs fatales OpenTTD : message mémorisé, mais `abort`/`_exit` terminent le
  module (#60) ; callback JS à ajouter.
- Warnings de threads linkgraph : sans impact mesuré, à nettoyer.
- Quota Actions : politique de cache 1 h appliquée et vérifiée.

### Prochaines étapes

1. Sauvegardes locales UI et gestion des véhicules (#32, #29).
2. Join en cours et reprise réseau (#38/#39), lockstep moteur réel.
3. Rejeu de commandes (#12) et delta carte (#69).
4. Release v0.1 : PWA, desktop, documentation utilisateur.

## 2026-11-17 — v1.5.2 à v1.5.4, correctifs propriétaire

### v1.5.2

- Correctifs de rendu et de gameplay issus des retours en jeu.
- Moteur et E2E maintenus verts.

### v1.5.3

- Routes à sens unique et à double sens, orientation des véhicules.
- Dépôts praticables, arrêt de bus aligné, ponts et tunnels.
- Cascades (#226) et props hors de l’eau (#227).
- 1 269 tests, E2E complets, perf 107/107.

### v1.5.4

- **Eau** (#242) : composantes 4-connexes rendues au niveau le plus bas,
  suppression des cascades cubiques, écluses conservées, berges recarvées.
- **Ponts** (#243) : culées recalées sur les berges, tolérance d’un niveau.
- **Tunnels** (#244) : galerie complète, obscurité, véhicule masqué.
- **Abri de bus** (#245) : 0,34 tuile, sur le trottoir.
- **Sens unique** (#246) : flèches sur le fantôme et la route.
- **Dépôts/bus** (#247) : A* sans traversée, caps cardinaux, arrivées uniques,
  cargaison conservée.
- E2E solo fiabilisé (pause moteur + snapshot forcé).
- 14 scénarios E2E verts, perf 107/107, paquets macOS publiés.

Décision : aplatir les nappes au niveau le plus bas est un compromis assumé
pour supprimer les cubes d’eau ; un canyon sec peut apparaître là où OpenTTD
avait plusieurs niveaux. Une cascade à pente continue reste une piste si ce
compromis est refusé.
