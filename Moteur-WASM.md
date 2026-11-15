# Moteur WASM

## 1. Principe

OpenTTD n'est pas réimplémenté. On compile le C++ original en WebAssembly avec
Emscripten, en mode **headless**, puis on l'expose à JavaScript via un pont
minimal. Le frontend ne voit jamais les structures internes du jeu : il envoie
des commandes et lit des snapshots.

```
engine/
  upstream.lock        # OpenTTD 15.3 + SHA256, OpenGFX 8.0 + SHA256, emsdk
  patches/             # patches appliqués aux sources upstream
  bridge/              # pont C++ (ottd_bridge.cpp, web_v.cpp)
  scripts/fetch.sh     # téléchargement vérifié + extraction
  scripts/build.sh     # Docker ou emsdk natif + build WASM + publication
  scripts/smoke.mjs    # boot Node, newgame, ticks, déterminisme
  upstream/            # sources extraites (gitignoré)
  .cache/              # emsdk / cmake locaux (gitignoré)
  build/               # artefacts de build (gitignoré)
public/engine/         # module + wasm + data servis par Vite (gitignoré)
```

## 2. Versions épinglées

| | |
|---|---|
| Upstream | OpenTTD **15.3** (`5ea21eea…73be7`) |
| Baseset | OpenGFX **8.0** (`43a0c1da…903be`) |
| Toolchain | emsdk **3.1.57** (Dockerfile upstream) |
| Options | `OPTION_DEDICATED=ON`, `OPTION_OTT3D_BRIDGE=ON`, `OPTION_USE_ASSERTS=OFF`, `Release` |
| Cible | `wasm32-unknown-emscripten` |

**OpenGFX est obligatoire** : depuis OpenTTD 15.3, aucun graphisme jouable n'est
fourni. Sans baseset, `HandleBootstrap()` échoue avant toute génération de
carte. OpenGFX 8.0 (GPL-2.0) est téléchargé et préchargé dans `/baseset`.

## 3. Build

### Prérequis

- Node 22.
- Soit une image Docker `emsdk-openttd` construite depuis
  `os/emscripten/Dockerfile`, soit un emsdk natif 3.1.57 + CMake.
- ~10 Go d'espace disque, ~30 min à froid.

### Commandes

```bash
npm run engine:fetch     # télécharge et vérifie OpenTTD + OpenGFX
npm run engine:build     # auto : Docker si dispo, sinon emsdk local
npm run engine:test      # smoke test Node + déterminisme
```

Variantes :

```bash
bash engine/scripts/build.sh --native
bash engine/scripts/build.sh --native --baseline   # build dédié standard
bash engine/scripts/build.sh --native --clean      # reconstruction complète
```

### Fallback natif (sans Docker)

Le chemin Docker est implémenté, mais Docker Hub peut bloquer la récupération
des métadonnées de l'image. Sur macOS, le build validé utilise emsdk natif :

```bash
git clone --depth 1 --branch 3.1.57 \
  https://github.com/emscripten-core/emsdk.git engine/.cache/emsdk
engine/.cache/emsdk/emsdk install 3.1.57
engine/.cache/emsdk/emsdk activate 3.1.57

python3 -m venv engine/.cache/cmake-venv
engine/.cache/cmake-venv/bin/pip install cmake

npm run engine:build
```

`build.sh` active automatiquement `engine/.cache/emsdk`, trouve CMake dans le
venv, installe le port `contrib.liblzma` et force `EMSDK_PYTHON` vers le Python
système (le Python embarqué d'emsdk 3.1.57 n'a pas `_lzma` sur macOS).

### Artefacts

```
public/engine/opentt3d-engine.js     133 K
public/engine/opentt3d-engine.wasm   9,3 M
public/engine/opentt3d-engine.data   6,8 M   (OpenGFX + baseset)
```

Le build baseline standard (`--baseline`) produit `openttd.html/js/wasm/data`
dans `engine/build/wasm-baseline/` pour vérifier qu'Emscripten fonctionne
indépendamment du pont.

### CI

Le build WASM n'est pas exécuté à chaque PR : un build à froid coûte ~30-40 min
de quota Actions. Le workflow **manuel** `.github/workflows/engine.yml` installe
emsdk 3.1.57, compile, lance le smoke test et publie les artefacts 1 jour. Il
n'utilise aucun cache persistant (> 1 h interdit). Pour un usage régulier,
préférer `npm run engine:build` en local. Le chemin Docker reste à valider
(#59).

## 4. Driver web

Le build dédié fournit un driver `dedicated` bloquant. Le pont ajoute
`src/video/web_v.cpp` :

- initialise un écran factice, sans mémoire vidéo inutile ;
- aucun thread console, aucune attente bloquante ;
- `MainLoop()` retourne immédiatement ;
- `openttd_main` est patché sous `__EMSCRIPTEN__` pour rendre la main sans
  `PostMainLoop()`.

Le pont pilote ensuite `GameLoop()` / `InputLoop()` / `UpdateWindows()` un nombre
contrôlé de fois.

## 5. API du pont

```c
int      ottd_boot(void);
int      ottd_new_game(uint32_t seed, uint32_t w, uint32_t h);
int      ottd_step(uint32_t ticks);
uint32_t ottd_tick(void);
uint64_t ottd_hash(void);
int      ottd_snapshot_json(char* out, int capacity);
void     ottd_shutdown(void);
const char* ottd_last_error(void);
```

### Séquence de démarrage

```
JS: charger le module WASM (createOpenTT3DEngine)
    ottd_boot()                  // drivers web/null, console, un tick
    ottd_new_game(42, 128, 128)  // settings, StartNewGameWithoutGUI, génération
    boucle: ottd_step(1)         // la génération est pompée dans new_game
    ottd_snapshot_json(...)      // état minimal
    boucle nominale: ottd_step(n)
    ottd_shutdown()              // module à jeter ensuite
```

Détails :

- `ottd_boot` lance OpenTTD avec
  `-v web -m null -s null -b null -c /openttd.cfg -r 640x480 -Q`.
- `ottd_new_game` valide la taille (64..4096, puissance de 2), fixe
  `generation_seed`, `map_x/y`, appelle `StartNewGameWithoutGUI`, pompe la
  génération de façon synchrone et crée une entreprise locale.
- `ottd_step(0)` est un no-op.
- `ottd_shutdown` appelle `PostMainLoop()` ; le module n'est pas réutilisable.

### Snapshot actuel (minimal)

`ottd_snapshot_json` renvoie `tick`, date, dimensions, compteurs (entreprises,
villes, industries, véhicules, gares) et dimensions. Il retourne la taille
requise, terminateur inclus, si le buffer est trop petit. Les tableaux carte
complets (`kind`, `heightMap`, `owner`, `slope`, `flags`, `trackBits`) restent à
livrer (#10).

Le mois est en base 0 comme dans OpenTTD : le frontend affiche `month + 1`.

## 6. Déterminisme

Vérifié sur deux instances indépendantes :

```
seed 42, 128×128, 2 000 ticks
tick 3282, 28/1/1950, 9 villes, 13 industries
hash 0xd60509d5b2eb3fe1  (identique sur les deux instances)
10 000 ticks supplémentaires : OK
```

Le hash FNV-1a 64 bits couvre dimensions, tick, compteurs, tous les tiles
(`type`, `height`, `owner`, `slope`, `m8`) et tous les véhicules (effets inclus).

Le hash de référence changera à chaque mise à jour upstream ou de baseset : il
doit être figé comme test de non-régression à chaque version.

Règles :

- graine fixée avant `StartNewGameWithoutGUI` ; OpenTTD seede son PRNG avec
  `generation_seed` ;
- aucune dépendance à l'horloge murale dans les ticks ;
- l'ordre des commandes d'un tick doit être stable (à venir) ;
- mêmes binaire, réglages et commandes ⇒ même hash.

## 7. Performance mesurée

| Scénario | Résultat |
|---|---|
| 128×128, 2 000 ticks | 16 ms (~125 000 ticks/s) |
| 10 000 ticks | 40 ms |
| 256×256, génération | ~68–71 ms |
| 256×256, snapshot minimal | ~0,001 ms |
| Mémoire WASM | 32 Mio |

Les cibles 30 ticks/s sont largement dépassées ; le coût dominant sera le
snapshot carte complet et le rendu, pas la simulation.

## 8. Debug et pièges

- `-c /openttd.cfg` est volontaire : le répertoire de travail reste `/`, où sont
  préchargés `/baseset` et `/lang`. Un autre chemin casse la découverte du
  baseset.
- `-Q` évite le scan NewGRF au boot.
- `-sINVOKE_RUN=0` empêche `main()` de démarrer à l'instanciation.
- Sur macOS, le Python emsdk 3.1.57 n'a pas `_lzma` : utiliser le Python système.
- Le module Node a besoin d'un shim `window` et de `getPreloadedPackage` pour le
  `.data` ; le navigateur n'a pas ce problème.
- Les erreurs fatales OpenTTD (`UserError`, `FatalError`) appellent
  `_exit()`/`abort()` et tuent le module ; `ottd_last_error()` ne couvre que les
  erreurs du pont.
- Warnings de threads `ottd:linkgraph` au boot : pthreads désactivés, OpenTTD
  continue. Sans impact mesuré, à nettoyer.
- Un module = une partie logique. Pour du multi-partie dans le même process,
  instancier plusieurs modules.

## 9. Limites actuelles

- Snapshot minimal, pas de tableaux carte ni de delta.
- Pas de configuration de partie (climat, année, IA, difficulté).
- Pas de commandes de construction ni de save/load.
- Pas de gestion propre des erreurs fatales.
- Chemin Docker non validé dans cet environnement.
- Build CI et intégration `EngineDriver` à faire.

## 10. Suites

1. **#10** — snapshot carte complet + delta + test 256×256 < 10 ms.
2. **#12** — save/load et journal de commandes rejouable.
3. **#11** — commandes de construction via `DoCommandP`.
4. **#13** — loader TypeScript et bascule `MockEngine` → WASM.
5. **#60** — configuration de partie et propagation des erreurs fatales.
6. **#59** — CI moteur WASM (cache ≤ 1 h, artefact, Docker ou natif).
