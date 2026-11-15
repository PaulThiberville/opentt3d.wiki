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

### Artefacts publiés

Les binaires ne sont jamais committés. Ils sont publiés dans la release
préliminaire **`engine-latest`** :

- `opentt3d-engine.js`, `.wasm`, `.data`, `SHA256SUMS.txt` ;
- le workflow Pages les télécharge dans `public/engine/` avant le build
  (`gh release download engine-latest`, tolérant à l'absence) ;
- le mock reste le moteur par défaut ; `?engine=wasm` active le moteur réel.

Mise à jour manuelle après un rebuild :

```bash
cd public/engine
shasum -a 256 opentt3d-engine.{js,wasm,data} > SHA256SUMS.txt
gh release upload engine-latest \
  opentt3d-engine.js opentt3d-engine.wasm opentt3d-engine.data SHA256SUMS.txt \
  --clobber
```

Toute mise à jour doit être testée en local puis sur Pages (`?engine=wasm`).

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
int      ottd_new_game_ex(uint32_t seed, uint32_t w, uint32_t h, const char* config_json);
int      ottd_set_game_config(const char* config_json);
int      ottd_step(uint32_t ticks);
uint32_t ottd_tick(void);
uint64_t ottd_hash(void);
int      ottd_snapshot_json(char* out, int capacity);
int      ottd_snapshot_map(uint8_t* out, int capacity);
int      ottd_command(const char* json, char* out, int capacity);
const char* ottd_command_result(void);
int      ottd_company_id(void);
int      ottd_save_size(void);
int      ottd_save(uint8_t* out, int capacity);
int      ottd_load(const uint8_t* data, int len);
void     ottd_shutdown(void);
const char* ottd_last_error(void);
```

Codes de retour de `new_game` : `0` OK, `1` boot manquant, `2` taille
invalide, `3` génération incomplète, `4` configuration invalide (aucune partie),
`5` partie jouable mais IA incomplètes (détail dans `ottd_last_error`).

### Snapshot carte (binaire v1)

`ottd_snapshot_map` renvoie le nombre d'octets requis ; si le buffer est trop
petit (ou `NULL`), rien n'est écrit. `-1` si aucune partie n'est en cours.

Layout little-endian :

| Offset | Taille | Champ |
|---:|---:|---|
| 0 | u32 | magic `0x314D544F` (`OTM1`) |
| 4 | u16 | version = 1 |
| 6 | u16 | header size = 64 |
| 8 | u32 | width |
| 12 | u32 | height |
| 16 | u32 | tile_count |
| 20 | u32 | layer_count = 6 |
| 24 | u32 | sequence |
| 28 | u32 | tick |
| 32 | u32 | flags (bit 0 = snapshot complet) |
| 36 | u32 | data_offset = 136 |
| 40 | u32 | directory_offset = 64 |
| 44 | u32 | bytes_per_layer = tile_count |
| 48 | — | réservé |

Répertoire à l'offset 64 : 6 entrées de 12 octets
(`layer_id u8`, `elem_size u8`, flags `u16`, offset `u32`, length `u32`).
Couches dans l'ordre : `kind`, `heightMap`, `owner`, `slope`, `flags`,
`trackBits`. Taille totale : `136 + 6 × w × h` (393 352 o en 256×256).

Unités : hauteur 0..15, pente brute 0..63, owner 0..14 ou 255, `trackBits` = `m8`
brut, positions des entités en tuiles fractionnaires. `x`/`y` des véhicules =
px / 16 ; `z` en demi-niveaux.

Les tableaux doivent être appelés **dos à dos** avec le JSON, sans `step()`
entre les deux : ils se coordonnent par `meta.tick`.

### Snapshot entités (JSON v1)

`ottd_snapshot_json` fournit :

- `meta` : protocol, tick, hash (hex), sequence ;
- `economy` : année, mois base 0, jour, `dayFraction` (0..73), vitesse, pause ;
- `map` : descripteur binaire (width, height, encoding, bytes, layers) ;
- `counts` ;
- `companies`, `towns`, `industries` (position/emprise `width`/`height`,
  production, transporté, stocks), `stations`, `vehicles` (type, position,
  direction, vitesse en tuiles/jour, statut, cargaison) ;
- `config` : valeurs effectives demandées (climat, année, difficulté, IA,
  villes, industries, graine, taille, nom) ;
- `warnings` : IA partielles, etc. ;
- `news`/`events` : vides pour l'instant.

Le buffer de dimensionnement et l'écriture produisent exactement la même
longueur (séquence stable). Le mois est en base 0 : le frontend affiche
`month + 1`.

Mapping des tuiles : `MP_CLEAR` → grass/rough/clear, `MP_RAILWAY` → rail,
`MP_ROAD` → road, `MP_HOUSE` → house, `MP_TREES` → trees, `MP_STATION` →
station/airport/dock, `MP_WATER` → water/coast/canal/river, `MP_INDUSTRY` →
industry, `MP_TUNNELBRIDGE` → bridge/tunnel, `MP_OBJECT` → object,
`MP_VOID` → void. Drapeaux : eau, neige, désert, forêt tropicale, pont, tunnel,
signal, électrifié.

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
- `ottd_new_game_ex` valide la taille (64..4096, puissance de 2), applique la
  configuration, fixe `generation_seed`, `map_x/y`, appelle
  `StartNewGameWithoutGUI`, pompe la génération de façon synchrone, crée
  l'entreprise locale puis les entreprises IA demandées.
- `ottd_step(0)` est un no-op.
- `ottd_shutdown` appelle `PostMainLoop()` ; le module n'est pas réutilisable.

### Configuration de partie (#60)

`ottd_set_game_config(json)` mémorise la configuration du prochain
`ottd_new_game` ; `ottd_new_game_ex(seed,w,h,json)` la fournit explicitement.
L'ancien `ottd_new_game(seed,w,h)` reste compatible et consomme la config en
attente ou les défauts.

| Champ | Type / bornes | Effet |
|---|---|---|
| `climate` / `landscape` | `temperate`, `subarctic`, `subtropical`, `toyland` | paysage |
| `start_year` / `startYear` | 1800..2200 | année de départ (+ fin ≥ départ+50) |
| `difficulty` | 0..3 ou `easy/normal/hard/expert` | préréglage de difficulté |
| `ai_companies` / `aiCompanies` | 0..14 | entreprises IA créées après génération |
| `towns` | 1..5000 | nombre cible de villes |
| `industries` | 1..5000 | nombre cible d'industries |
| `disasters` | booléen | force les désastres |
| `map_size` / `size` | 64..4096, puissance de 2 | doit égaler `w` et `h` |
| `game_name` / `gameName` | chaîne | mémorisé et renvoyé dans le snapshot |

Préréglages de difficulté (niveau 1 = défauts OpenTTD 15.3) :
`0 facile`, `1 normale`, `2 difficile`, `3 experte` (capital, prêt, coûts de
construction/véhicules, vitesse des concurrents, tolérance, désastres). Une
configuration invalide renvoie le code 4 sans démarrer de partie.

Les villes et industries sont des **cibles** : le nombre effectif peut varier
selon le climat et le terrain.

### Entreprises IA

- `engine/ai/opentt3d` : IA minimale et déterministe, préchargée dans `/ai` par
  le patch CMake. OpenTTD ne fournit aucun script IA dans ses sources.
- Création via `DoStartupNewCompany(true, id)` pour chaque IA demandée, ids
  libres croissants.
- L'IA choisit la paire de villes la plus proche (tri déterministe), pose deux
  gares routières, une route en L, un dépôt, achète deux bus et les met en
  route. Repli : gares + dépôt + bus même si la route échoue ; pas de
  terraformage, 12 paires essayées.
- Si `DummyAI` est détecté, le pont renvoie le code 5 et un warning.

Scénario de référence : seed 42, 128×128, subarctic, 2000, difficulté 2, 2 IA,
12 villes, 16 industries, 5 000 ticks → **3 entreprises, 4 gares, 4 véhicules**,
hash `0x36df13b20b5dd44c`. Sans configuration, le hash de référence reste
`0xd60509d5b2eb3fe1`.

### Erreurs fatales

Le patch `0003-ott3d-error-hook.patch` ajoute un hook appelé par `UserErrorI` et
`FatalErrorI` : le message est copié dans `ottd_last_error()`, le pont sort de
la partie. `abort()`/`_exit()` terminent ensuite le module WASM ; il n'y a pas
encore de callback JS structuré.

### Commandes (#11)

```c
int ottd_command(const char* json, char* out, int capacity);
const char* ottd_command_result(void);
int ottd_company_id(void);
```

`ottd_command` exécute une intention `build`/`vehicle` et publie toujours un
résultat JSON (`ottd_command_result`), recopié dans `out` si la capacité suffit.
`out == NULL` est recommandé. Codes : `0` OK, `1` aucune partie, `2` JSON
invalide, `3` commande inconnue, `4` paramètre invalide, `5` entreprise
inexistante, `6` refus OpenTTD (état inchangé), `7` buffer trop petit, `8` non
supporté.

| Outil | Support |
|---|---|
| `road`, `rail` | segment droit ou L, tuile isolée, pente refusée |
| `station` | rail multi-tuiles (`platforms`×`length`, `direction`), route passage |
| `depot` | route/tram/rail, direction auto |
| `signal` | bloc simple |
| `clear` | tuile ou rectangle, préflight atomique ≤ 1024 tuiles |
| `bridge`, `tunnel` | non supportés (`NOT_SUPPORTED`) |
| `vehicle` | buy/sell/start/stop/order (gare/dépôt) ; refit non supporté |

Toutes les commandes passent par `Command<CMD_*>::Unsafe` (chemin IA) avec
`AutoRestoreBackup<CompanyID>`. Les tronçons/zones sont testés en entier avant
la première exécution : un refus laisse carte et hash identiques.

Scénario de référence (`engine/scripts/commands.mjs`) : route 5 tuiles, gare
routière, dépôt, bus ; rail 5 tuiles, gare 3 tuiles, signal, dépôt, train ;
trésorerie 100 000 → 83 574 ; hash `0x4dbe391a6aab7912`.

Unités : `from`/`to` en tuiles entières, `direction` `ne|se|sw|nw` ou `0..3`,
`axis`/`order` `x|y`, ordres ajoutés à la tournée existante. Le loader exécute
ces commandes et injecte le message de résultat dans les news du snapshot
suivant.

### Sauvegarde / chargement mémoire (#61)

```c
int ottd_save_size(void);
int ottd_save(uint8_t* out, int capacity);
int ottd_load(const uint8_t* data, int len);
```

`ottd_save_size` produit la sauvegarde de l'état courant et renvoie sa taille ;
le résultat est mis en cache jusqu'au prochain `ottd_step`, `ottd_command`,
`ottd_new_game*` ou `ottd_load`. `ottd_save` recopie ce conteneur : si `out`
est `NULL` ou trop petit, elle renvoie la taille requise sans rien écrire.
`ottd_load` accepte l'absence de partie (instance fraîchement bootée) et
reconstruit une partie complète.

Le conteneur est little-endian :

| Offset | Taille | Champ |
|---:|---:|---|
| 0 | u32 | magie `0x5333544F` (`OT3S`) |
| 4 | u16 | version = 1 |
| 6 | u16 | taille d'en-tête = 32 |
| 8 | u32 | taille de la charge `.sav` |
| 12 | u32 | tick au moment de la sauvegarde (diagnostic) |
| 16 | u64 | FNV-1a 64 des métadonnées puis du `.sav` |
| 24 | u32 | taille des métadonnées du pont |
| 28 | u32 | réservé = 0 |
| 32 | — | métadonnées, puis `.sav` OpenTTD standard |

Les métadonnées (36 octets fixes + nom de partie + avertissements) conservent
la configuration du pont que le `.sav` ne contient pas : paysage, année,
difficulté, nombre d'IA demandées, villes, industries, taille, désastres et
nom de partie. La charge utile à partir de `32 + metadata_size` est un fichier
`.sav` OpenTTD 15.3 standard (en-tête `OTTX`/`OTTZ`/`OTTN` et compression
officielle) : elle peut être extraite pour une sauvegarde locale.

Codes de retour (`ottd_last_error` renseigné) :

| Code | Sens |
|---:|---|
| `0` | succès |
| `-1` | sauvegarde impossible : aucune partie en cours |
| `-2` | module non démarré (`ottd_boot` requis) |
| `-3` | argument invalide (`NULL`, longueur nulle) |
| `-4` | conteneur tronqué, corrompu, mauvaise magie/version/somme |
| `-5` | sauvegarde de sécurité impossible (état inchangé) |
| `-6` | OpenTTD a refusé le `.sav` ; état précédent restauré |
| `-7` | OpenTTD a refusé et la restauration a échoué |

Avant tout chargement, le conteneur est validé (taille, magie, version, somme
de contrôle, métadonnées) *sans toucher à l'état*. Si le `.sav` est bien formé
mais qu'OpenTTD échoue malgré tout (`SlError` remet les pointeurs à zéro), le
pont sauvegarde l'état courant avant l'essai puis le recharge en cas d'échec :
une sauvegarde tronquée ou aléatoire laisse le module utilisable. Un
chargement réussi restaure le tick, les PRNG, la carte, les entreprises, les
véhicules, l'économie et les réglages ; l'entreprise locale n'étant pas dans le
`.sav`, elle est réaffectée à la première entreprise jouable (comme
`OnStartGame`). Les séquences de snapshot repartent à zéro.

Le chargement passe par le chemin officiel `LoadWithFilter` avec un filtre
mémoire (aucun fichier MEMFS) et reproduit `SafeLoad` + `SM_LOAD_GAME` :
`_game_mode = GM_NORMAL`, `ResetGRFConfig`, `ResetWindowSystem`. La sauvegarde
utilise `SaveWithFilter` en mode synchrone (`threaded = false`).

Les scripts IA sont sauvegardés par OpenTTD. L'IA minimale du dépôt implémente
`Save()`/`Load()` pour mémoriser que sa liaison initiale est déjà construite :
après un chargement, `Start()` ne reconstruit pas une seconde ligne. Un script
IA tiers qui ne persiste pas son état redémarrerait sa logique au chargement
(comportement standard des scripts Squirrel d'OpenTTD) ; c'est à vérifier pour
tout resync avec IA (#38).

Mesures locales (macOS, seed 42, 200 ticks) :

| Carte | Taille | Sauvegarde | Chargement |
|---|---:|---:|---:|
| 128×128 | 31,0 Kio | ~13 ms | ~40 ms |
| 256×256 | 84,3 Kio | ~26 ms | ~43 ms |
| 512×512 | 327,7 Kio | ~92 ms | ~70 ms |

Le `.sav` est compressé en LZMA par défaut ; la taille croît avec la carte.
Le coût de chargement (~40 ms minimum) domine : un resync réseau doit donc
être asynchrone ou amorti, pas exécuté à chaque tick.

## 6. Déterminisme

Vérifié sur deux instances indépendantes :

```
seed 42, 128×128, 2 000 ticks
tick 3282, 28/1/1950, 9 villes, 13 industries
hash 0xd60509d5b2eb3fe1  (identique sur les deux instances)
10 000 ticks supplémentaires : OK
```

Scénario configuré (#60) : seed 42, 128×128, subarctic, 2000, difficulté 2,
2 IA → hash `0x36df13b20b5dd44c` (4 gares, 4 véhicules). Config alternative
(toyland, 1950, 0 IA) → hash `0x5d046d1996052863`.

Le hash FNV-1a 64 bits couvre dimensions, tick, compteurs, tous les tiles
(`type`, `height`, `owner`, `slope`, `m8`) et tous les véhicules (effets inclus).

Depuis #61, un aller-retour `ottd_save` → `ottd_load` dans une instance neuve
doit reproduire exactement le même hash et le même tick. Vérifié pour le
scénario seed 42 / 128×128 / 200 ticks (`0xd23f6a173accdd2d`), puis après
1 000 ticks sur les deux instances (`0xf8f45d2da71da6b2`), y compris après des
commandes route/rail (`engine/scripts/save.mjs`). Avec deux IA, le hash reste
identique au chargement et après 500 ticks : les gares et véhicules ne sont pas
dupliqués.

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
| 128×128, snapshot carte / JSON | 0,12 ms / 0,15 ms |
| 256×256, snapshot carte / JSON | 0,50 ms / 0,64 ms |
| 128×128, 2 IA, 5 000 ticks | ~52–67 ms |
| 128×128, sauvegarde / chargement | ~13 ms / ~40 ms (31 Kio) |
| 256×256, sauvegarde / chargement | ~26 ms / ~43 ms (84 Kio) |
| 512×512, sauvegarde / chargement | ~92 ms / ~70 ms (328 Kio) |
| Mémoire WASM | 32 Mio |

Les cibles 30 ticks/s sont largement dépassées, et le snapshot complet coûte
moins d'1 ms. Le coût dominant sera le rendu et le transfert réseau des
sauvegardes, pas la simulation.

## 8. Debug et pièges

- `-c /openttd.cfg` est volontaire : le répertoire de travail reste `/`, où sont
  préchargés `/baseset` et `/lang`. Un autre chemin casse la découverte du
  baseset.
- `-Q` évite le scan NewGRF au boot.
- `-sINVOKE_RUN=0` empêche `main()` de démarrer à l'instanciation.
- Sur macOS, le Python emsdk 3.1.57 n'a pas `_lzma` : utiliser le Python système.
- Le module Node a besoin d'un shim `window` et de `getPreloadedPackage` pour le
  `.data` ; le navigateur n'a pas ce problème.
- **`locateFile` est indispensable** : sans lui, Emscripten cherche `.wasm` et
  `.data` à la racine de la page et échoue avec « No available language packs ».
  Le loader dérive les chemins du répertoire du module.
- Les erreurs fatales OpenTTD passent par `_ottd_fatal_error_hook` (patch 0003) :
  le message est mémorisé dans `ottd_last_error()`, puis `abort()`/`_exit()`
  terminent le module. Sous Node, `ShowOSErrorBox` peut ensuite lever faute de
  DOM, mais le message est déjà disponible.
- Warnings de threads `ottd:linkgraph` au boot : pthreads désactivés, OpenTTD
  continue. Sans impact mesuré, à nettoyer.
- Un module = une partie logique. Pour du multi-partie dans le même process,
  instancier plusieurs modules.

## 9. Limites actuelles

- Snapshot carte complet à chaque appel, pas encore de delta (#69).
- Waypoints et bouées non exposés ; `news`/`events` vides.
- L'IA livrée est volontairement minimale (une ligne de bus, pas de
  terraformage) ; sur un terrain extrême, elle peut rester sans infrastructure.
- Villes et industries sont des cibles : le nombre effectif peut varier.
- `ottd_init(config)` global, `start_ai`/`stop_ai` à chaud ne sont pas exposés.
- Le save/load est synchrone et copie tout l'état : ~40 ms au minimum pour
  128×128, ~70 ms pour 512×512. Pas de sauvegarde incrémentale ni de streaming.
- Le conteneur `OT3S` est versionné ; un `.sav` d'une autre version d'OpenTTD
  est refusé par `ottd_load` (avec restauration de l'état précédent).
- Les séquences de snapshot repartent à zéro après un chargement : le client
  doit traiter un snapshot complet, pas un delta.
- Le branchement `EngineDriver.save/load` côté TypeScript reste à faire (#61).
- Les erreurs fatales mémorisent le message mais terminent toujours le module.
- Mémoire fixe de 32 Mio dans le build : `memoryMiB` est une exigence vérifiée,
  pas un redimensionnement.
- Chemin Docker non validé ; build CI manuel (#59).
- Défaut frontend = mock ; le moteur réel s'active via `?engine=wasm`.

## 10. Suites

1. **#11** — commandes de construction via `DoCommandP` et peuplement du monde.
2. **#12** — journal de commandes rejouable et hash de non-régression, en
   s'appuyant sur le save/load mémoire livré en #61.
3. **#38** — join en cours et resynchronisation par sauvegarde (le conteneur
   `OT3S` fournit l'état complet, à transférer hors du tick loop).
4. **#69** — delta de carte par rectangles sales (optionnel tant que le snapshot
   complet reste < 2 ms).
5. **#59** — valider le workflow CI moteur et automatiser la publication de
   `engine-latest`.
6. **#24** — valider les performances sur GPU matériel.

## 11. Loader et moteur réel

`src/engine/loadEngine.ts` + `src/engine/WasmEngine.ts` branchent le module sur
le contrat `EngineDriver` :

- import dynamique ESM (`import(/* @vite-ignore */ url)`) : le build réussit même
  sans artefacts ; erreurs typées (`module-missing`, `module-invalid`,
  `instantiation-failed`, `memory`) ;
- `locateFile` dérivé du répertoire du module ;
- `mapBinary.ts` décode OTM1 (magic, version, répertoire, 6 couches, offsets,
  tick) et copie chaque couche hors du heap ;
- `worldJson.ts` mappe les entités JSON vers `WorldSnapshot` ;
- `snapshot()` appelle JSON et carte **dos à dos** et vérifie `map.tick` ;
- `newGame()` transmet climat, année, difficulté, IA et taille via
  `ottd_new_game_ex` (allocation `stringToUTF8`) ; repli sur l'ancien
  `ottd_new_game` avec avertissement si le build ne l'expose pas ;
- `save/load` disposent désormais de l'API C `ottd_save_size`/`ottd_save`/
  `ottd_load` ; le branchement `EngineDriver.save/load` (allocation, copie du
  heap) reste à faire dans `WasmEngine` (#61) ;
- `EngineStatus.warnings` et `onWarning` exposent les warnings du pont
  (IA partielles, mémoire, options non supportées).

Sélection : `?engine=mock|wasm` (mock par défaut), tailles **128/256/512**
(puissance de 2 exigée par le pont). Une pastille en bas à gauche indique le
moteur actif.

Performances navigateur (SwiftShader, à confirmer sur GPU) :

| Carte | Snapshot | `step(30)` | Mémoire | Draw calls |
|---|---|---|---|---|
| 128 low | ~0,44 ms | ~0,3 ms | 32 Mio | 27 |
| 256 medium | ~1,6 ms | ~0,7 ms | 32 Mio | 54 |

![Moteur réel 128×128](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F13%2F2026%2F11%2Fwasm-128-f483375e.png?alt=media&token=df7e60ba-2412-4013-8d4a-8c4f88407c76)
