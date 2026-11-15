# Architecture

## 1. Principes

1. **Le moteur reste OpenTTD.** Aucune règle de simulation n'est réécrite en
   JavaScript. Le C++ original est compilé en WebAssembly et exécuté en
   headless.
2. **Le frontend est un client de présentation.** Il lit des snapshots, envoie
   des commandes, et n'invente jamais d'état de jeu.
3. **Aucun backend applicatif.** Chaque pair exécute la simulation. Le réseau ne
   transporte que des commandes, des hashes et, en secours, des sauvegardes.
4. **Déterminisme d'abord.** Toute fonctionnalité doit rester rejouable à
   l'identique (même binaire + même seed + mêmes commandes = même hash).
5. **Documentation unique.** Le wiki est la seule source de vérité.

## 2. Vue d'ensemble

```
┌────────────────────────────── navigateur ──────────────────────────────┐
│                                                                        │
│  ┌──────────────┐   WorldSnapshot    ┌──────────────────────────────┐  │
│  │  UI (DOM/TS) │◀───────────────────│  Game (orchestrateur)        │  │
│  │  HUD, menus  │                    │  boucle, horloge, sélection  │  │
│  └──────┬───────┘                    └───────┬──────────────▲────────┘  │
│         │ EngineCommand                      │ snapshot     │ commandes │
│         ▼                                    ▼              │          │
│  ┌──────────────────────────────────────────────────────┐   │          │
│  │  EngineDriver (WASM)                                 │   │          │
│  │  OpenTTD headless · 30 ticks/s · déterministe        │───┘          │
│  └───────────────┬──────────────────────────────────────┘              │
│                  │ hash / save / load                                  │
│  ┌───────────────▼──────────────────────────────────────┐              │
│  │  NetSession (lockstep)                               │              │
│  │  commandes horodatées · hash · resync · lobby         │              │
│  └───────────────┬──────────────────────────────────────┘              │
│                  │ WebRTC DataChannel (Trystero)                       │
└──────────────────┼──────────────────────────────────────────────────────┘
                   │ signalisation Nostr (relais publics)
              autres pairs
```

## 3. Composants

### 3.1 Moteur (`engine/`, `src/engine/`)

- `engine/` : sources OpenTTD épinglées (non committées), patches, pont C++,
  scripts de build.
- `src/engine/protocol.ts` : contrat TypeScript versionné.
- `src/engine/EngineDriver.ts` : façade WASM réelle.
- `src/engine/MockEngine.ts` : moteur simulé pour le frontend et les tests
  réseau.

Le pont expose un cycle de vie minimal :

```c
int      ottd_init(const char* config_json);
int      ottd_new_game(uint32_t seed, uint32_t w, uint32_t h, const char* config_json);
int      ottd_step(uint32_t ticks);
uint32_t ottd_tick(void);
uint64_t ottd_hash(void);
int      ottd_command(const char* json);
int      ottd_snapshot(uint8_t* out, size_t capacity, size_t* written);
int      ottd_save(uint8_t* out, size_t capacity, size_t* written);
int      ottd_load(const uint8_t* data, size_t len);
void     ottd_shutdown(void);
```

Le snapshot complet est produit lors du premier appel puis à la demande ; les
mises à jour suivantes ne renvoient que la carte si elle a changé, et toujours
les entités.

### 3.2 Jeu (`src/game/`)

`Game` possède la boucle : il fait avancer le moteur, récupère les snapshots,
met à jour la sélection et transmet les commandes. Il ne connaît ni Three.js ni
le DOM. Il reçoit un `EngineDriver` et un `NetSession` injectables (testabilité).

Responsabilités :

- horloge de simulation (30 ticks/s) et interpolation (60 fps) ;
- file de commandes locale, estampillée par le lockstep ;
- sélection, survol, mode de placement ;
- bus d'événements interne (`sim:tick`, `selection`, `command`, `notify`,
  `net:status`).

### 3.3 Rendu (`src/render/`)

`Renderer` construit la scène Three.js et délègue :

- `TerrainLayer` : chunks, pentes, eau, côtes.
- `CityLayer` / `IndustryLayer` : bâtiments et volumes.
- `VehicleLayer` : instancing + interpolation.
- `VegetationLayer` : arbres et props.
- `OverlayLayer` : sélection, fantômes de construction, marqueurs.
- `CameraController` : orbite/pan/zoom, bornes, suivi.
- `Picking` : écran → tuile/entité.

Aucune couche ne simule : elles lisent `WorldSnapshot` et interpolent entre deux
positions connues.

### 3.4 UI (`src/ui/`)

DOM + CSS, sans framework lourd. Écrans, HUD, panneaux, notifications. L'UI émet
des intentions (`Game.command()`), jamais des mutations d'état.

### 3.5 Réseau (`src/net/`)

- `transport.ts` : Trystero (WebRTC) ou BroadcastChannel (local).
- `lobby.ts` : état du salon, hôte autoritaire.
- `directory.ts` : annuaire public Nostr (NIP-78).
- `session.ts` : lockstep, hash, reprise, migration d'hôte.

Détail dans [Réseau P2P](Reseau-P2P).

## 4. Flux de données

### 4.1 Boucle locale (solo)

```
rAF(now):
  dt = min(now - last, 100ms)
  n = clock.ticksDue(dt)            // 30 ticks/s
  engine.step(n)                    // simulation
  snap = engine.snapshot()          // à 5 Hz
  game.apply(snap)
  renderer.render(alpha, dt)        // interpolation vers 60 fps
  ui.update(snap, dt)
```

### 4.2 Multijoueur (lockstep)

```
input local → commande sans tick
  → NetSession la garde et l'envoie à l'hôte
hôte: au tick T, finalise le tour T+D (D = input delay)
  → diffuse {tick, commands[]}
pair: exécute le tick T uniquement quand le tour est reçu
  → moteur déterministe → même état
toutes les 50 ticks: hash; désaccord → resync par sauvegarde
```

## 5. Frontières et règles de dépendance

```
src/ui  ──▶ src/game ──▶ src/engine (contrat)
src/render ─▶ src/game (types) ──▶ src/engine/protocol
src/net ──▶ src/engine/protocol (commandes hashées)
```

- `src/engine/protocol.ts` ne dépend de rien.
- Le rendu ne parle jamais au moteur directement.
- Le réseau ne connaît ni Three.js ni le DOM.
- L'UI ne connaît pas Trystero.

## 6. Budgets

| Élément | Cible |
|---|---|
| Tick moteur (256×256, 4 IA, ~200 véhicules) | < 16 ms à 30 ticks/s |
| Snapshot complet | < 10 ms |
| Hash d'état | < 2 ms |
| Frame rendu (qualité moyenne) | < 16,6 ms |
| Build initial WASM + data compressé | < 8 Mo |
| Mémoire WASM | < 512 Mo, croissance contrôlée |
| Latence perçue en local | < 150 ms |

## 7. Démarrage et génération de carte

1. Le loader télécharge et instancie le module WASM (progression affichée).
2. `ottd_init` initialise OpenTTD en mode dédié, sans SDL ni audio.
3. `ottd_new_game(seed, w, h, config)` configure les réglages et lance la
   génération ; `ottd_step` pompe la génération jusqu'à `ready`.
4. Le premier snapshot complet construit la scène 3D.
5. Le jeu passe en boucle nominale.

## 8. Déterminisme

Conditions :

- même build WASM (version épinglée, hash binaire) ;
- mêmes réglages de nouvelle partie (seed, taille, climat, difficulté, IA) ;
- mêmes commandes appliquées aux mêmes ticks ;
- aucune dépendance à l'horloge murale, au fuseau, à la locale ou au hasard du
  navigateur dans une commande.

Le hash couvre carte, entreprises, véhicules, économie et files de commandes.
Un désaccord déclenche une sauvegarde de l'hôte et un rechargement du pair.

## 9. Threading

- **Étape 1 (M1–M2)** : moteur sur le thread principal. Simple, compatible avec
  tous les navigateurs.
- **Étape 2 (M2)** : déplacement dans un Web Worker, snapshots transférés en
  `ArrayBuffer`. Pas de `SharedArrayBuffer` requis au départ.
- **Étape 3 (si nécessaire)** : threads Emscripten pour la génération de carte
  et les chemins, derrière un feature flag. Le déterminisme doit être préservé.

## 10. Modes de défaillance

| Panne | Comportement attendu |
|---|---|
| WASM indisponible / WebGL absent | écran explicatif, pas de crash |
| Génération échouée | retour au menu avec le message moteur |
| Pair perdu | pause du lockstep, message, reprise ou migration |
| Hash divergent | resynchronisation par sauvegarde, compteur de desyncs |
| Hôte perdu | migration vers le pair au plus faible index |
| Sauvegarde corrompue | refus, conservation de l'ancienne |
| Mémoire WASM saturée | message clair, retour menu, sauvegarde proposée |

## 11. Sécurité et confiance

- Pas d'anti-triche : l'hôte est autoritaire sur le tick et les commandes ; les
  pairs valident la forme et la taille des messages, pas l'intention.
- Aucune donnée personnelle collectée, aucun compte.
- Les relais Nostr ne voient que des métadonnées de lobby.
- Les commandes reçues sont limitées en taille, en type et en débit.
- Les sauvegardes importées sont traitées comme non fiables (taille, parsing).

## 12. Décisions liées

Voir [Décisions (ADR)](Decisions) : ADR-0001 à ADR-0007.
