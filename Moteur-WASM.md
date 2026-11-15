# Moteur WASM

## 1. Principe

OpenTTD n'est pas réimplémenté. On compile le C++ original en WebAssembly avec
Emscripten, en mode **dédié/headless**, puis on l'expose à JavaScript via un pont
minimal. Le frontend ne voit jamais les structures internes du jeu : il envoie
des commandes et lit des snapshots.

```
engine/
  upstream.lock        # tag OpenTTD + SHA256 du tarball
  patches/             # patches appliqués aux sources upstream
  bridge/              # pont C++ (ottd_bridge.cpp, web_v.cpp)
  scripts/fetch.sh     # téléchargement + vérification + extraction
  scripts/build.sh     # docker emsdk + host tools + build WASM + copie
  scripts/smoke.mjs    # boot Node, newgame, step, hash
  upstream/            # sources extraites (gitignoré)
  build/               # artefacts de build (gitignoré)
public/engine/         # module + wasm servis par Vite (gitignoré)
```

## 2. Version épinglée

| | |
|---|---|
| Upstream | OpenTTD **15.3** |
| Licence | GPL-2.0 |
| Toolchain | emsdk **6.0.1** (image Docker officielle OpenTTD) |
| Options | `OPTION_DEDICATED=ON`, `OPTION_USE_ASSERTS=OFF`, `Release` |
| Cible | `wasm32-unknown-emscripten` |

Le fichier `engine/upstream.lock` contient l'URL, la taille et le SHA256. Toute
mise à jour d'upstream est une tâche dédiée : rebaser les patches, relancer les
tests de déterminisme, mettre à jour ce wiki.

## 3. Build

### Prérequis

- Docker Desktop (ou moteur Docker) opérationnel.
- Node 22 pour le harness.
- ~10 Go d'espace disque et ~30 min pour un build complet à froid.

### Commandes

```bash
npm run engine:fetch     # télécharge et vérifie OpenTTD 15.3
npm run engine:build     # construit l'image emsdk, les outils hôte et le WASM
npm run engine:test      # smoke test Node : boot, newgame, 2000 ticks, hash
```

Le build :

1. construit `emsdk-openttd` depuis `os/emscripten/Dockerfile` ;
2. compile les outils hôte (`strgen`, `settingsgen`) en natif ;
3. applique les patches et copie le pont dans l'arbre source ;
4. compile le jeu en WASM dédié ;
5. copie `opentt3d-engine.js` et `opentt3d-engine.wasm` dans `public/engine/`.

Les artefacts ne sont **jamais committés**. La CI les produit et les publie
comme artefact de workflow ou release.

## 4. Driver web

Le build dédié d'OpenTTD fournit un driver vidéo `dedicated` qui bloque dans sa
`MainLoop()` et lit l'entrée console. Pour le Web, nous ajoutons un driver
`web` :

- initialise un écran factice (mémoire vidéo nulle si possible) ;
- ne crée ni thread console ni attente bloquante ;
- `MainLoop()` retourne immédiatement après l'initialisation ;
- `openttd_main` rend la main sans appeler `PostMainLoop()` (patch
  `__EMSCRIPTEN__`), afin que le pont puisse piloter la boucle.

Le pont appelle ensuite `GameLoop()` / `StateGameLoop()` un nombre contrôlé de
fois par `ottd_step()`.

## 5. API du pont

```c
int      ottd_boot(void);
int      ottd_new_game(uint32_t seed, uint32_t w, uint32_t h);
int      ottd_step(uint32_t ticks);
uint32_t ottd_tick(void);
uint64_t ottd_hash(void);
int      ottd_command(const char* json);
int      ottd_snapshot_json(char* out, int capacity);
int      ottd_save(char* out, int capacity);
int      ottd_load(const char* data, int length);
void     ottd_shutdown(void);
const char* ottd_last_error(void);
```

### Séquence de démarrage

```
JS: charger le module WASM
    ottd_boot()                  // drivers, settings, console
    ottd_new_game(seed, 256,256) // lance la génération
    boucle: ottd_step(1)         // pompe la génération jusqu'à ready
    premier snapshot complet     // construction de la scène 3D
    boucle nominale              // 30 ticks/s
```

### Snapshot

- Premier appel : carte complète + entités.
- Appels suivants : `map: null` si la carte n'a pas changé ; entités toujours.
- Le pont remplit un buffer fourni par JS (taille demandée puis allouée) pour
  éviter les fuites et les vues sur un heap qui grandit.

## 6. Déterminisme

Le déterminisme est la propriété la plus importante du projet : il rend le
lockstep possible et les replays fiables.

Règles :

- mêmes binaire, réglages, seed et commandes ⇒ même état ;
- aucune commande ne lit l'horloge murale, la locale, le fuseau ou un aléa JS ;
- l'ordre des commandes dans un tick est stable (tri par entreprise puis
  séquence d'arrivée) ;
- la génération de carte utilise le PRNG d'OpenTTD, seedé explicitement ;
- le hash couvre carte, entreprises, véhicules, économie et files.

Tests :

1. deux instances WASM, même seed, 10 000 ticks sans commande → hash égaux ;
2. même scénario avec commandes scriptées → hash égaux ;
3. save → load → 1 000 ticks → hash égal au chemin direct ;
4. rejeu d'un journal de commandes → hash final identique.

Un désaccord de hash en jeu déclenche une resynchronisation (voir
[Réseau P2P](Reseau-P2P)).

## 7. Mémoire et performance

- Mémoire initiale 256 Mo, croissance autorisée, plafond logiciel à 1 Go.
- Snapshots copiés, pas de pointeurs persistants.
- Objectif : 30 ticks/s en < 16 ms (256×256, 4 entreprises, ~200 véhicules).
- Le hash doit rester < 2 ms ; sinon, échantillonner ou incrémentaliser.
- Étape ultérieure : moteur dans un Web Worker, transfert d'`ArrayBuffer`.

## 8. Debug

- `ottd_last_error()` pour les erreurs de boot/commande.
- Logs Emscripten activables via `OTT3D_DEBUG=1` (variable de build).
- Console OpenTTD accessible via la commande `console` pour les scénarios.
- En cas de crash WASM : conserver le `.wasm` exact, le seed et le journal de
  commandes ; joindre les logs au ticket.

## 9. Risques connus

| Risque | Mitigation |
|---|---|
| Build dédié Emscripten non supporté officiellement | patches minimaux, CI dédiée, upstream épinglé |
| Boucle bloquante / attente console | driver web non bloquant |
| Baseset/OpenGFX requis | préchargement du baseset libre, pas d'asset propriétaire |
| Mémoire WASM | snapshots copiés, worker, plafonds |
| Déterminisme entre navigateurs | même binaire, pas de flottants non contrôlés, tests multi-navigateurs |
| Rebase upstream coûteux | patches petits, pont isolé, tests automatiques |

## 10. État

Le spike #8 est en cours : baseline de build, driver web, pont minimal et harness
Node. Les résultats et les commandes exactes seront consignés ici à l'issue du
spike.
