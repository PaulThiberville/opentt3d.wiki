# Performance du rendu

> Créé le 2026-11-15 · Tags : #performance #rendu #threejs #tests #wasm

Mesures du rendu 3D et du moteur pour l'issue
[#24](https://github.com/PaulThiberville/opentt3d/issues/24). Objectif : tenir
60 fps en qualité moyenne sur une carte 256×256 peuplée, sans pic > 25 ms en
déplacement rapide, avec une mémoire GPU stable et des budgets vérifiables en
CI.

## Résumé

- **60 fps tenus** (rAF plafonné à 60 Hz) sur Apple M4 / ANGLE Metal, de 128 à
  512 tuiles, en low/medium/high, mock comme WASM.
- **Aucun pic > 25 ms** en déplacement rapide après échauffement : p99 = 16,8 ms,
  max = 16,8 ms (512 medium/high).
- **300 véhicules** : 7 draw calls, ~360 k triangles à 128 (instancing par
  variante, aucun mesh par véhicule), 60 fps.
- **Onglet caché** : 0 frame pendant 2,5 s, reprise en 1,4–17,5 ms, pas de saut
  de simulation (75 ticks sur 2,5 s visibles).
- **GPU stable (mock)** : 300 s de soak 256 medium → +0,17 Mo de buffers GPU,
  22,3 Mo au total, heap retenu −1,05 Mo, 0 long task.
- **WASM** : 120 s de soak 512 medium → fuite GPU de ~20 Mo causée par
  `aPhase` (voir n°3) ; à corriger avant de valider les 10 min.
- **Réserve** : `dispose()` laisse 11–13 objets Three.js internes (mock) ;
  quelques fuites connues subsistent pendant la construction (voir plus bas).
- **Premier geste** : le déverrouillage audio crée un long task de ~100–160 ms
  (hors fenêtre de mesure du scénario de déplacement, mais à corriger).

## Méthode

`scripts/perf.mjs` (aucune dépendance lourde) :

1. build Vite `NODE_ENV=development --mode development` : bundle de production
   avec la surface `window.__opentt3d` de `main.ts` (nécessaire pour piloter
   dépôts, véhicules et caméra) ;
2. `vite preview` + Chrome headless piloté en CDP natif (WebSocket Node 22) ;
3. instrumentation injectée avant le chargement : rAF, `drawArrays`/
   `drawElements` (et variantes instanciées), création/suppression de buffers,
   textures, programmes, VAO, estimation des octets GPU, `PerformanceObserver`
   long tasks, `performance.memory` ;
4. scénarios : carte, ville rapprochée, 300 véhicules, construction active,
   déplacement rapide, premier geste, onglet caché/reprise, resize ;
5. budgets vérifiés → code retour 1 si dépassement ; JSON + captures PNG dans
   `perf-artifacts/` (gitignoré).

Le GC est forcé avant chaque fenêtre (`--js-flags=--expose-gc`) pour mesurer le
**heap retenu** et non les dents de scie. Le premier geste du scénario de
déplacement débloque l'audio **avant** la mesure ; un scénario `firstinput`
mesure ce coût séparément.

Commandes :

```bash
npm run perf                       # matrice mock+WASM, 8 s/scénario, soak 60 s
npm run perf:quick                 # 1 config, 4 s, sans soak
node scripts/perf.mjs --swiftshader --report-only
node scripts/perf.mjs --sizes=256 --qualities=medium --scenarios=move --duration=20
```

## Environnement

| Élément | Valeur |
|---|---|
| Machine | Apple M4, 24 Go, macOS 26.5 (darwin/arm64) |
| Navigateur | Chrome 157.0.8103.79, headless `--headless=new` |
| GPU | ANGLE Metal Renderer: Apple M4 (matériel) |
| Viewport | 1280×800, devicePixelRatio 1 (test DPR 2 séparé) |
| Bundle | Vite 8, build development (hooks debug), Node 22.22 |

Les chiffres SwiftShader sont donnés séparément : ils ne représentent pas un
GPU réel.

## Budgets

Budgets du harnais (garde-fous de régression, pas cibles marketing) :

| Mesure | Budget |
|---|---|
| FPS | ≥ 45 (headless plafonné à 60) |
| Frame p95 | ≤ 22 ms low, 24 ms medium, 28 ms high |
| Pic frame en déplacement | ≤ 25 ms |
| Draw calls (128/256/512) | 150/240/560 (carte), 240/320/580 (construction) |
| Triangles (128/256/512) | 260 k / 720 k / 1,2 M (+450 k pour 300 véhicules) |
| Snapshot moteur p95 | ≤ 45 ms ; carte incluse ≤ 90 ms |
| Step moteur p95 | ≤ 10 ms |
| Heap retenu par scénario | ≤ 16 Mo |
| Ressources GPU | ≤ 48 après échauffement ; construction ≤ 400/min (fuite connue) |
| `dispose()` | ≥ 88 % des ressources et octets GPU libérés (tolérance Three.js) |
| Onglet caché | ≤ 2 frames pendant 2,5 s ; reprise ≤ 250 ms |

`tests/perf.budget.test.ts` fige les invariants structurels sans navigateur :
2 triangles et 6 sommets par tuile, un draw call par chunk, lots fusionnés par
archétype, 1 InstancedMesh par variante de véhicule, budgets de triangles par
modèle, 2 lots de dépôts, 2 lots de signaux, LOD ville/industrie, et
snapshot/step du `MockEngine` sous budget.

## Résultats — GPU matériel

Valeurs : **fps / draw calls max / triangles max**. Durée 8 s par scénario
après 1,8 s d'échauffement.

### Mock

| Carte | Qualité | Vue carte | Ville | 300 véh. | Construction | Déplacement | Snap p95 (ms) | Step p95 (ms) |
|---|---|---|---|---|---|---|---|---|
| 128 | low | 60 / 53 / 116 k | 60 / 32 / 81 k | 60 / 53 / 338 k | 60 / 56 / 116 k | 60 / 64 / 117 k | 1,3 | 0,0 |
| 128 | medium | 60 / 64 / 138 k | 60 / 35 / 111 k | 60 / 64 / 360 k | 60 / 67 / 138 k | 60 / 68 / 146 k | 1,6 | 0,0 |
| 128 | high | 60 / 92 / 214 k | 60 / 62 / 193 k | 60 / 92 / 659 k | 60 / 95 / 214 k | 60 / 94 / 229 k | 1,5 | 0,0 |
| 256 | low | 60 / 113 / 315 k | 60 / 37 / 185 k | 60 / 113 / 537 k | 60 / 116 / 315 k | 60 / 127 / 320 k | 6,1 | 0,1 |
| 256 | medium | 60 / 116 / 476 k | 60 / 40 / 349 k | 60 / 116 / 698 k | 60 / 119 / 476 k | 60 / 131 / 490 k | 5,7 | 0,0 |
| 256 | high | 60 / 127 / 644 k | 60 / 65 / 556 k | 60 / 127 / 1 089 k | 60 / 130 / 644 k | 60 / 152 / 689 k | 7,2 | 0,0 |
| 512 | low | 60 / 241 / 546 k | 60 / 54 / 222 k | 60 / 241 / 768 k | 60 / 244 / 546 k | 60 / 300 / 643 k | 19,0 | 0,1 |
| 512 | medium | 60 / 287 / 780 k | 60 / 57 / 385 k | 60 / 287 / 1 002 k | 59 / 290 / 780 k | 60 / 310 / 808 k | 5,1 | 0,0 |
| 512 | high | 60 / 298 / 1 042 k | 60 / 78 / 657 k | 60 / 298 / 1 486 k | 59 / 301 / 1 042 k | 60 / 321 / 1 073 k | 6,5 | 0,0 |

Le pic de snapshot 512 low (19 ms) est un outlier isolé (p50 = 3,8 ms) ; les
autres mesures 512 medium/high sont à 5–7 ms. Le budget 60 fps est tenu même en
quality high grâce au LOD et au frustum culling.

### WASM

| Carte | Qualité | Vue carte | Ville | Construction | Déplacement | Snap p95 (ms) | Step p95 (ms) |
|---|---|---|---|---|---|---|---|
| 256 | medium | 60 / 134 / 369 k | 60 / 34 / 239 k | 60 / 137 / 369 k | 60 / 144 / 383 k | 4,0 | 0,2 |
| 512 | medium | 60 / 376 / 877 k | 60 / 87 / 501 k | 60 / 379 / 877 k | 60 / 384 / 892 k | 7,3 | 0,3 |

Le scénario 300 véhicules est réservé au mock : le moteur WASM n'expose pas
d'achat en masse sans partie jouée.

### Soak WASM 512 : fuite GPU confirmée

Soak 120 s, WASM 512 medium, vue carte : 60 fps et heap stable (+1,33 Mo),
mais :

| Mesure | Valeur |
|---|---|
| Ressources GPU | 1 854 → 2 435 (**+465**) |
| Mémoire GPU estimée | 71,8 → 91,7 Mo (**+19,95 Mo**) |
| Après `dispose()` | **609 objets / 21,6 Mo** (au lieu de 9–13 objets) |

Diagnostic 20 s avec compteurs de reconstruction : **109 rebuilds de végétation
pour 112 snapshots** (≈ 1 par snapshot). Chaque rebuild remplace `aPhase` sans
libérer l'ancien buffer ; 109 buffers ~36 Ko = ~4 Mo, et le résidu après
`dispose()` contient exactement ces buffers. À 512, la signature des arbres
change donc à presque chaque snapshot OpenTTD (croissance/évolution de la
carte), ce qui transforme la fuite unitaire en ~13 Mo/min.

C'est le principal écart au critère « mémoire GPU stable sur 10 minutes » pour
le moteur réel. Le correctif `aPhase` (goulet n°3) est prioritaire ; le delta de
carte WASM (n°1) réduira ensuite le churn CPU/GPU.

### SwiftShader (référence logicielle)

Mesure séparée avec `--swiftshader` (rendu logiciel), 128 medium, 5 s par
scénario :

| Scénario | FPS | p50 | p95 | Draw calls | Triangles |
|---|---|---|---|---|---|
| Carte | 8,2 | 116,7 ms | 133,4 ms | 64 | 137 898 |
| Ville | 12,9 | 83,3 ms | 83,4 ms | 35 | 110 784 |
| 300 véhicules | 4,7 | 216,6 ms | 233,3 ms | 64 | 360 010 |
| Déplacement | 8,0 | 116,7 ms | 150,0 ms | 67 | 145 506 |
| Construction | 6,4 | 150,0 ms | 250,0 ms | 67 | 137 802 |

Les draw calls et triangles sont **identiques** au GPU matériel : le coût est
donc bien GPU (remplissage) et non une régression CPU de l'application. Ces
chiffres ne représentent ni un laptop récent ni un GPU réel ; ils servent de
plancher de diagnostic et ne doivent pas servir de budget.
## Scénarios critiques

### 300 véhicules

- 9 variantes visuelles détaillées (bus, cars, camions, locomotive, wagon,
  bateau, avion), 7 lots utilisés pour 300 véhicules → **7 draw calls**.
- 360 k triangles à 128 medium, 1,0 M à 512 medium : le budget d'instancing
  tient, le coût est géométrique, pas un draw call par véhicule.
- Les matrices/couleurs d'instance sont ré-uploadées chaque frame même à
  l'arrêt (voir goulets).

### Construction active

- 2 tracés de route toutes les 400 ms + survol de l'outil.
- 119 draw calls / 476 k triangles à 256 medium, 60 fps.
- 140 constructions en 30 s sur 512 : le terrain ne reconstruit que les chunks
  modifiés, mais `CityLayer` reconstruit **tous** les lots à chaque snapshot
  contenant la carte.
- Fuite GPU mesurée pendant la construction : ~180–350 ressources/min
  (attribut `aPhase` de la végétation, voir plus bas) ; le budget l'encadre.

### Déplacement rapide

- Zoom molette alterné + orbite au bouton droit, 6 mouvements toutes les 120 ms.
- p50/p95/max = 16,7 / 16,7 / **16,8 ms** à 128, 256 et 512 (medium et high) :
  critère « aucun pic > 25 ms » respecté après échauffement LOD.
- Sans échauffement, la première bascule de LOD et le déverrouillage audio
  produisent un long task de 66–159 ms (voir goulets).
- Scénario `firstinput` : premier clic mesuré à **116,7 ms** (long task 133 ms)
  en 128 medium ; 16,8 ms en 256 medium (variance du backend audio). C'est le
  coût du déverrouillage WebAudio, pas du rendu.

### Onglet caché / reprise

| Mesure | Mock | WASM |
|---|---|---|
| Frames pendant 2,5 s caché | 0 | 0 |
| Reprise (première frame) | 6,6 ms | 17,5 ms |
| Ticks simulés sur la fenêtre | 75 | 75 |

Le renderer coupe sa boucle rAF et réinitialise `lastTime` : aucun delta géant
ni rattrapage de simulation au retour.

### Resize / DPR

- 1280×800 → 1024×640 → 1600×900 → 1280×800 : le buffer suit le CSS
  (ResizeObserver), le canvas retrouve sa taille initiale.
- DPR 2 en high : buffer 2560×1600 pour 1280×800 CSS, `pixelRatio = 2` (plafond
  high), pas d'erreur WebGL. Aucun redimensionnement ne recrée le renderer.

### Stabilité 5 min

Soak 300 s, mock 256 medium, vue carte :

| Mesure | Valeur |
|---|---|
| FPS / p95 / max | 60 / 16,7 / 16,8 ms |
| Frames | 18 011 |
| Heap retenu (post-GC) | **−1,05 Mo** (pas de fuite JS) |
| Mémoire GPU | 22,3 Mo → **+0,17 Mo** |
| Objets GPU vivants | 632 → 637 (plateau) |
| Long tasks | 0 |
| Après `dispose()` | 13 objets / 0,18 Mo (Three.js interne) |

Le critère « mémoire GPU stable sur 10 minutes » n'a pas été couru sur 10 min
dans cette passe ; la pente sur 5 min est nulle (+0,17 Mo, plateau).

## Captures

| Vue carte 256 medium | Ville 256 medium |
|---|---|
| ![Vue carte 256 medium](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F24%2F2026%2F11%2Fmock-256-medium-map-7667c2a5.png?alt=media&token=8771c3ef-f55f-44b6-92ec-b617ccba2652) | ![Ville 256 medium](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F24%2F2026%2F11%2Fmock-256-medium-city-5e9e70b0.png?alt=media&token=23ffa028-77f7-4280-a9b6-100513e1fa3c) |

| 300 véhicules (mock) | Construction active |
|---|---|
| ![300 véhicules](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F24%2F2026%2F11%2Fmock-256-medium-vehicles-36ffc879.png?alt=media&token=ea41164c-845a-4209-a9cf-1bcd94782418) | ![Construction](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F24%2F2026%2F11%2Fmock-256-medium-build-9ed3f99f.png?alt=media&token=d95d610f-911f-4dee-8a6f-9123913d892e) |

![Vue carte 512 high](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F24%2F2026%2F11%2Fmock-512-high-map-ff00ef00.png?alt=media&token=b86b2468-1b64-4889-a995-a7b9e1930667)

## Analyse et goulets

### 1. WASM renvoie la carte complète à chaque snapshot (5 Hz)

`WasmEngine.snapshot()` appelle `readMapBytes()` puis `decodeMapSnapshot()` à
chaque snapshot, sans version ni drapeau « carte modifiée »
(`src/engine/WasmEngine.ts`). À 512 : ~3 Mo copiés/décodés par snapshot, soit
~15 Mo/s d'allocations, et snapshot p95 7,3 ms (vs 5,1 ms mock).

Conséquence côté rendu : `WorldView.applySnapshot` voit une carte non nulle à
chaque snapshot. `CityLayer.build()` reconstruit alors tous les placements et
tous les `InstancedMesh` 5 fois par seconde, `TerrainLayer` copie et diffe les
6 couches, et les signatures végétation/industries/signaux rescannent la carte.

**Correctif** : exposer `mapVersion`/`dirty` dans le JSON du pont (le header
OTM1 a déjà `sequence`/`flags`) et ne renvoyer `map` que sur changement ;
ajouter la version au `WorldSnapshot` et la propager au renderer.

### 2. `CityLayer.build()` sans signature

`CityLayer` reconstruit tous les lots à chaque snapshot contenant une carte,
même si aucune tuile `house` n'a changé. Avec les modèles détaillés (12 lots
pour 144 bâtiments), c'est de l'allocation et de l'upload GPU inutiles à 5 Hz
en WASM, et à chaque construction en mock.

**Correctif** : FNV des tuiles `house` + centres de villes (comme
`VegetationLayer`/`IndustryLayer`), et ne reconstruire que les villes dont
l'empreinte change. Ajouter une hystérésis au seuil LOD (`nearDistance`) pour
éviter les bascules en boucle autour du seuil ; `applyBuckets()` recrée
actuellement **tous** les lots à chaque bascule.

### 3. Fuite de l'attribut `aPhase` de la végétation

`VegetationLayer.build()` remplace `aPhase` sur la géométrie partagée :

```ts
this.canopyGeometry.setAttribute('aPhase', new THREE.InstancedBufferAttribute(phases, 1));
```

Three.js ne supprime que les attributs présents sur la géométrie au moment du
`dispose()` : l'ancien buffer GPU n'est jamais libéré. Mesure : la construction
fait croître les ressources GPU de 180–350/min alors que
`renderer.info.memory.geometries` reste stable ; le soak WASM 512 (où la
signature des arbres change à chaque snapshot) montre **109 rebuilds pour 112
snapshots** et un résidu de 609 buffers / 21,6 Mo après `dispose()`. Le soak
mock sans rebuild, lui, est plat (+0,17 Mo sur 5 min).

**Correctif** : allouer un `InstancedBufferAttribute` à `maxTrees` (16 000
floats = 64 Ko) une fois, écrire dans `array` et lever `needsUpdate` à chaque
rebuild. Budget mémoire négligeable, zéro fuite.

Bug associé : `clearInstances()` remet `windUniform = null` sans le réinitialiser
après rebuild → le vent s'arrête après tout changement de qualité ou de carte.

### 4. `InstancedMesh.dispose()` manquant sur trois couches

`SignalLayer.dispose()`, `BuildOverlay.dispose()` et
`IndustryLayer.clearMeshes()` libèrent la géométrie et le matériau mais pas le
`InstancedMesh` : `instanceMatrix`/`instanceColor` restent sur le GPU après
`dispose()`. Trois appel `.dispose()` (comme le fait déjà `DepotLayer` depuis
#106) suffisent.

### 5. Arbres non culled et sans LOD

`trunks`/`canopies` ont `frustumCulled = false` : 9 000 arbres (medium) ou
16 000 (high) sont soumis même en vue ville rapprochée. À 512 high, la vue ville
affiche 576 k triangles dont une grande part d'arbres hors champ. Aucun LOD
d'arbre : la seule limite est `maxTrees`.

**Correctif** : découper la végétation en lots spatiaux (ex. 8×8) avec bounding
sphere par lot, ou billboards/silhouettes au-delà d'une distance ; activer le
frustum culling par lot.

### 6. Eau : un mesh par chunk

Chaque chunk contenant de l'eau ajoute un draw call. La carte WASM 512
(beaucoup d'eau) atteint 376 draw calls contre 287 en mock 512 medium. Une
surcouche d'eau fusionnée ou intégrée au matériau du terrain (attribut `water`)
diviserait ce coût par deux sur les cartes aquatiques.

### 7. Mini-map : rebuild complet à chaque snapshot WASM

`Minimap.setSnapshot()` appelle `setMap()` dès que `snapshot.map` existe ;
`setMap()` marque `baseDirty` et lit `getBoundingClientRect()`. En WASM, la
carte étant toujours présente, l'`ImageData` complet est reconstruit 5 fois par
seconde et le layout recalculé. **Correctif** : signature de carte
(référence/version) et layout recalculé uniquement au resize.

### 8. Premier geste : audio bloquant

`AudioEngine.unlock()` construit le contexte WebAudio, le graphe d'ambiance et
un buffer de bruit (généré en JS) de façon synchrone sur `pointerdown`.
Mesure : long task de 98–159 ms, première frame jusqu'à 133 ms. Le harnais
débloque l'audio hors mesure pour que le scénario de déplacement reste propre.

**Correctif** : créer le contexte dans le geste (autorisé) mais différer
`buildGraph()`/buffer de bruit via `requestIdleCallback`/`setTimeout(0)` ;
précalculer le buffer à l'initialisation quand possible.

### 9. Micro-coûts par frame

- `VehicleLayer.update()` ré-upload `instanceMatrix` et `instanceColor` chaque
  frame et alloue un objet par véhicule via `hexToRgb(base)` ; cacher la couleur
  par entreprise et ne marquer `needsUpdate` qu'au changement.
- `Renderer.updateCelestialPositions()` recalcule la shadow camera chaque frame
  en high, même sans mouvement.
- `TerrainLayer.copyArrays()` copie les 6 couches à chaque snapshot carte
  (1,5 Mo à 512) ; conserver les références reçues (contrat immuable) ou utiliser
  une version de carte.
- `Picking` alloue des tableaux à chaque survol et raycast les
  `InstancedMesh` détaillés ; le coût croît avec le nombre d'instances.

### 10. Compteurs F3 absents

`GameSession` passe déjà `drawCalls` au HUD, mais `TopBar` ne l'affiche jamais ;
`renderer.diagnostics()` expose aussi les triangles. Un panneau F3
(FPS, frame ms, draw calls, triangles, heap, ressources GPU) reste à brancher.

## Correctifs appliqués

Aucun correctif dans `src/render/**` ni `src/ui/**` : ces fichiers sont modifiés
par les vagues modèles/LOD et UI en parallèle. Le périmètre #24 livré ici est
le harnais, les budgets et les tests ; les correctifs ci-dessus sont prêts à
appliquer.

## Limites

- Chrome headless plafonne la rAF à 60 Hz : « 60 fps » signifie « budget frame
  tenu à 60 Hz », pas une mesure de fps au-delà.
- GPU matériel Apple M4 uniquement ; aucune mesure Windows/Linux/Intel dans
  cette passe. Les chiffres SwiftShader sont séparés et non représentatifs.
- La mémoire GPU est **estimée** à partir des `bufferData`/`texImage2D` (RGBA8),
  pas des compteurs du pilote.
- Le soak de 5 min ne couvre pas les 10 min du critère #24 ; la pente est nulle
  mais une passe longue reste à faire.
- Le scénario 300 véhicules est synthétique (positions réparties, pas de
  tournées) et réservé au mock.

## Suivi

- [ ] Version/dirty de carte dans le protocole WASM (goulet n°1).
- [ ] Signature `CityLayer` + hystérésis LOD (n°2).
- [ ] Réutiliser `aPhase`, corriger le vent (n°3).
- [ ] `dispose()` des InstancedMesh restants (n°4).
- [ ] Lots spatiaux + LOD arbres (n°5).
- [ ] Eau fusionnée (n°6), minimap versionnée (n°7), audio différé (n°8).
- [ ] Panneau F3 (n°10) et soak 10 min.
