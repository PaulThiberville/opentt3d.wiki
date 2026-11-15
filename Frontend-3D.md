# Frontend 3D

## 1. Objectif

Donner à OpenTTD une présentation 3D lisible, vivante et performante, sans
réécrire la simulation. Le rendu lit des snapshots et interpole ; il ne décide
jamais de l'état du jeu.

## 2. Stack

| Brique | Choix |
|---|---|
| Build | Vite 8 |
| Langage | TypeScript strict |
| Rendu | Three.js 0.187 |
| UI | DOM + CSS (pas de framework) |
| Tests | Vitest |
| Réseau | Trystero (voir [Réseau P2P](Reseau-P2P)) |

Pas de React/Vue : l'UI tycoon est dense mais largement statique ; du DOM
impératif bien structuré évite une couche de réconciliation et garde le contrôle
du budget frame.

## 3. Structure

```
src/
  main.ts               # bootstrap, canvas, chargement, erreurs
  game/
    Game.ts             # boucle 30 Hz, snapshots 5 Hz, interpolation
    bus.ts              # événements internes
    selection.ts        # modèle de sélection
    clock.ts            # accumulateur deducting ticks
  engine/
    protocol.ts         # contrat (source de vérité)
    EngineDriver.ts     # façade WASM
    MockEngine.ts       # monde simulé pour le frontend/tests
  render/
    Renderer.ts         # scène, caméra, qualité, dispose
    TerrainLayer.ts     # chunks, pentes, eau
    CityLayer.ts        # bâtiments
    IndustryLayer.ts    # industries
    VehicleLayer.ts     # véhicules instanciés
    VegetationLayer.ts  # arbres/props
    OverlayLayer.ts     # sélection, fantômes, marqueurs
    CameraController.ts # orbite/pan/zoom
    Picking.ts          # écran → tuile/entité
    quality.ts          # presets
  ui/
    Hud.ts              # barre, news, sélection
    screens/            # menu, nouvelle partie, réglages…
  style.css
```

## 4. Repères et conversions

- Monde en tuiles : X est, Y sud, Z haut.
- OpenTTD : 1 tuile = 16 px ; position véhicule en px → tuiles = px / 16.
- Hauteur : `heightMap` 0..15 → élévation visuelle
  `z = height * TILE_HEIGHT_UNIT` (constante de rendu, ex. 0,25 tuile par
  demi-niveau).
- Direction OpenTTD 0..255 → angle Three.js :
  `angle = -((direction / 256) * 2π) + offset` (à valider par un test).
- Pente OpenTTD : les bits de coins donnent les hauteurs des 4 sommets ; le
  maillage interpole ces sommets, pas la hauteur moyenne.

## 5. Terrain

### 5.1 Chunks

- Découpage 32×32 tuiles.
- Un `BufferGeometry` par chunk, sommets partagés aux bords pour éviter les
  fissures.
- Les couleurs viennent du type de tuile (herbe, eau, sable, roche, neige) avec
  variation déterministe par position.
- Rebuild uniquement les chunks dont les tuiles ont changé (delta de carte).

### 5.2 Eau

- Niveau d'eau global par chunk ou par tuile basse.
- Plan animé simple (normales procédurales ou texture de bruit) + écume de côte.
- Transparence contrôlée par preset qualité.

### 5.3 Coût

- Carte 256×256 : 64 chunks de 32×32 ; chargement initial < 500 ms.
- Budget : < 200 k triangles pour le terrain en qualité moyenne.

## 6. Entités

### 6.1 Véhicules

- `InstancedMesh` par type et par modèle.
- Position interpolée entre les deux derniers snapshots :
  `p = lerp(pA, pB, alpha)`.
- Direction : interpolation sur l'arc le plus court.
- Wagon de train : positions décalées le long de la voie, recalculées depuis les
  positions des véhicules de tête.
- Bateaux : hauteur d'eau ; avions : altitude de croisière.
- Couleur : couleur d'entreprise appliquée par instance (`instanceColor`).

### 6.2 Villes et industries

- **Villes** : 5 archétypes (maison, immeuble, commerce, église, entrepôt),
  3 variantes géométriques et 3 LOD, instanciés par archétype × variante.
  Toits à deux pans/pyramides, cheminées, fenêtres fusionnées (attribut
  `aWindow`), portes, seuils, auvents, balcons. Empreinte bornée à 0,88 tuile
  (`fitFootprint`).
- **Gares** : halle + quais couverts multi-tuiles, orientation déduite de
  l'emprise, tuiles de quai instanciées.
- **Dépôts** : corps neutre + livrée entreprise séparée, toit, auvent,
  ouverture, rails/route ; 4 draw calls max pour toute la carte.
- **Industries** : 8 archétypes (mine, centrale, usine, scierie, ferme, forêt,
  raffinerie, carrière), avec convoyeurs, silos, terrasses, tuyauteries, cuves,
  clôtures, stocks ; < 2 000 triangles par archétype.
- **LOD** : ville 45/80/120 tuiles, industrie 48/78/110 (low/medium/high) ;
  bascule au franchissement de seuil, pas par frame. Scène de référence :
  125 bâtiments, 5 gares, 2 dépôts, 5 industries → 31 draw calls.
- Fenêtres de ville/gares éclairées la nuit via le même attribut, sans draw
  call supplémentaire.
- **Aucun asset binaire** : tous les modèles sont construits en code Three.js
  (boîtes, prismes, cylindres, cônes, quads fusionnés, couleurs de sommets).

### 6.3 Végétation

- Arbres et props instanciés par chunk.
- Variation de taille/teinte par PRNG seedé sur (x, y).
- Vent : déplacement de sommets ou shader, désactivable en qualité basse.

## 7. Caméra

- Orbite autour d'un point cible, distance bornée, inclinaison 15°–80°.
- Pan : drag milieu, clic droit ou clavier ; edge scrolling optionnel.
- Zoom vers le curseur (molette), fluide et borné.
- Jamais sous le terrain : hauteur minimale calculée par raycast/heightmap.
- Modes : carte, quartier, suivi de véhicule, retour rapide.
- API : `jumpTo(x,y)`, `follow(vehicleId)`, `setZoom`, `orbit`.

## 8. Picking et sélection

- Raycast contre un maillage de picking simplifié (terrain), pas contre chaque
  tuile.
- Priorité : véhicule > gare/industrie > tuile.
- Surbrillance : contour d'entité, tuile surlignée, fantôme de construction
  valide/invalide.
- Sélection rectangle pour les véhicules.

## 9. Direction artistique

- **Low-poly stylisé**, héritage isométrique assumé : formes lisibles, couleurs
  saturées mais douces, pas de photoréalisme.
- Soleil chaud, ombres douces, brume légère, ciel dégradé.
- Cycle jour/nuit aligné sur la date de jeu : `phase = dayFraction / 74 + 0.30`
  (0 = minuit, 0.30 = 07:12, 0.50 = midi). Une nouvelle partie démarre le matin.
- La nuit reste bleutée et contrastée, mais les routes, rails, véhicules et
  reliefs doivent rester lisibles (émission nocturne dédiée).
- Échelle légèrement héroïque des véhicules pour la lisibilité.
- Palette par entreprise respectant les couleurs OpenTTD.

## 10. Qualité et performance

| Preset | Ombres | Eau | Végétation | Étoiles / fenêtres / fumée | DPR |
|---|---|---|---|---|---|
| Low | non | statique | 50 % (max 4 000) | non | 1 |
| Medium | non | animée | 80 % (max 9 000) | oui | ≤ 1,5 |
| High | 1 carte 2048 | animée | 100 % (max 16 000) | oui | ≤ 2 |

Le renderer applique un tone mapping ACES et un ciel dégradé ; il n'y a ni
cascades d'ombres ni post-traitement bloom/AO dans l'implémentation actuelle.
Options par preset : `nightSky` (étoiles/lune), `nightWindows` (fenêtres de
ville), `industrySmoke` (fumée). Low coupe les trois ; aucun preset ne recrée le
renderer.

Objectifs :

- 60 fps en medium sur laptop récent, carte 256×256 peuplée.
- Aucun pic > 25 ms lors d'un déplacement rapide.
- Instancing systématique ; aucun objet recréé par frame.
- `dispose()` complet : géométries, matériaux, textures, listeners.

Mesures GPU matériel, budgets et goulets : [[Performance-rendu]] (harnais
`npm run perf`, 15/11/2026).

## 11. UI

- HUD : trésorerie, revenus, date, vitesse, entreprises, news, minimap.
- Panneaux : ville, industrie, gare, véhicule, dépôt.
- Barre d'outils : routes, rails, gares, dépôts, signaux, ponts/tunnels.
- Écrans : menu, nouvelle partie, chargement, réglages, fin de partie.
- Style sombre, contrasté, français, raccourcis clavier affichés.
- Aucune valeur de jeu calculée dans l'UI : tout vient du snapshot.

## 12. Tests

- Unitaire : PRNG, indexation carte, interpolation, clamping caméra, conversion
  direction, décodage snapshot.
- Visuel : captures Playwright par écran et preset (M5).
- Performance : scénario de charge avec snapshot fixture.

## 13. Mode mock

Tant que le moteur réel n'est pas branché, `MockEngine` fournit un monde
déterministe complet (carte, villes, industries, véhicules, économie). Il permet
de développer le rendu, l'UI et le réseau sans WASM. Le contrat
[Protocole](Protocole) est identique : basculer sur le moteur réel ne doit
demander aucun changement de rendu.

## 14. Implémentation — vague 1 (PR #50)

![Vue carte 256×256](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F16%2F2026%2F11%2Fopentt3d-01-overview-b96e8a5a.png?alt=media&token=291c2b81-5af0-4f9a-b175-8fc0005cdf0a)

### Modules

| Fichier | Rôle |
|---|---|
| `src/game/Game.ts` | accumulateur 30 Hz, snapshots 5 Hz, alpha, pause/vitesse, FPS |
| `src/game/EventBus.ts` | bus typé |
| `src/game/interpolation.ts`, `vehicleInterpolation.ts` | interpolation, pool, anti-téléportation |
| `src/game/prng.ts` | mulberry32, bruit de valeur, FNV |
| `src/game/mapGrid.ts` | indexation, hauteurs de coin, échantillonnage |
| `src/engine/MockEngine.ts` | `EngineDriver` déterministe complet |
| `src/render/Renderer.ts` | WebGL, lumières, qualité, resize, dispose |
| `src/render/TerrainLayer.ts` | chunks, pentes, eau, océan |
| `src/render/CityLayer.ts` | bâtiments instanciés |
| `src/render/VegetationLayer.ts` | arbres/props instanciés, vent |
| `src/render/VehicleLayer.ts` | véhicules instanciés + modèles |
| `src/render/CameraController.ts` | caméra tycoon |
| `src/render/Picking.ts` | sélection |
| `src/render/WorldView.ts` | assemblage des couches |
| `src/ui/Hud.ts` | barre, aide, toasts, sélection |

### Contrôles

| Action | Commande |
|---|---|
| Orbite | clic droit ou Alt + glisser |
| Pan | clic gauche ou milieu |
| Zoom | molette (vers le curseur) |
| Déplacement | flèches / WASD |
| Rotation clavier | Q / E |
| Zoom clavier | + / − |
| Recentrer | Home |
| Suivre un véhicule | double-clic |
| Retour carte | Échap |
| Pause | Espace |

### Budget de rendu

- 1 draw call par variante de véhicule (7 lots utilisés pour 300 véhicules),
  lots fusionnés par archétype × variante pour les villes, 2–4 lots de dépôts,
  2 lots de signaux, 2 pour la végétation, 1 par chunk de terrain/eau.
- Mesuré sur Apple M4 (15/11/2026) : 116 draw calls / 476 k triangles en vue
  carte 256×256 medium ; 287 / 780 k en 512 medium ; 134 / 369 k en WASM 256.
- Instancing et pools : aucun objet recréé par frame. LOD ville (45/80/120
  tuiles) et industrie (48/78/110) ; arbres encore sans LOD spatial.
- Détail, budgets et limites : [[Performance-rendu]].

### Paramètres d'URL

`?seed=1337&size=256&quality=low|medium|high` (taille bornée 96–384).
En développement, `window.__opentt3d = { game, world, renderer, engine }`.

### Limites connues (vague 1)

- Mock uniquement ; l'adaptateur WASM est la prochaine étape (#13).
- Pente mock simplifiée (0..4), deltas de carte envoyés en entier puis diffés par
  chunk côté rendu.
- Wagons de train fusionnés (pas d'articulation).
- Picking sans test de profondeur entre catégories.
- FPS à confirmer sur GPU matériel (mesures initiales en SwiftShader).

## 15. Implémentation — vague 3 (PR #66, #67)

### Industries (#18)

- `industryPlan.ts` : 9 archétypes (mine, centrale, usine, scierie, ferme,
  forêt, raffinerie, carrière, générique), plans déterministes par id/kind.
- Emprise reconstruite par flood fill des tuiles `industry` contiguës ; routes,
  gares, rails, eau et bâti de ville exclus.
- `IndustryLayer.ts` : géométries fusionnées par archétype, cheminées, silos,
  stocks, chevalement, grumes, terrasses ; fumée instanciée ; LOD ; dispose.
- Surcoût mesuré : **+6 draw calls**, **+874 triangles** (0,2 %) en medium.
- Low : 5 draw calls, fumée coupée, 22 volumes.

### Cycle jour/nuit (#23)

- `dayNight.ts` : `phase = dayFraction / 74 + 0.30`, lissage sans saut à minuit.
- Soleil est → sud → ouest, élévation max ~58°, lune bleutée, 520 étoiles.
- Ciel et brume interpolés (nuit/aube/jour/crépuscule), exposition adaptée.
- `aNightGlow` sur le terrain : émission par type de tuile (route, rail, gare,
  eau…) sans draw call supplémentaire ; véhicules légèrement émissifs.
- Fenêtres de ville 2×3 allumées la nuit, sans géométrie ni draw call.
- Surcoût nuit : **+2 draw calls**, **+24 triangles** (étoiles + lune).
- `Renderer.setTimeOfDay(fraction, immediate?)`,
  `TerrainLayer.setNight`, `VehicleLayer.setNight`, `CityLayer.setNight`.

![Démarrage matin](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F18%2F2026%2F11%2Fstart-medium-256-v2-45926e50.png?alt=media&token=c372acb7-4cd6-409a-b42c-3e6eddf74161)
![Nuit carte](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F18%2F2026%2F11%2Fnight-medium-256-v2-ede02b82.png?alt=media&token=f1b79c42-8a89-438c-9ce3-23eb1fa4f963)

### Écrans et HUD (#26, #31, #73)

- `src/ui/screens/` : menu, nouvelle partie, chargement, réglages, pause, fin de
  partie, à propos, machine à états `ScreenManager`.
- Multijoueur : créer un salon, rejoindre/annuaire, salon (slots, couleurs,
  prêt, chat, invitation), écran de déconnexion.
- `src/ui/hud/` : barre tycoon, minimap canvas 2D interactive, sélection
  véhicule/ville/industrie/gare/tuile, news bornées, barre d'outils désactivée
  avec infobulles, aide, toasts, statut réseau.
- `GameSession` : moteur + boucle + rendu + HUD, `dispose()` complet, pause,
  réglages à chaud, `endGame()`, retour menu et relance ; en réseau, ticks et
  alpha viennent de `NetSession`.
- Réglages persistés `opentt3d.settings.v1` ; navigation clavier et focus piégé.
- `?autostart=1` démarre directement une partie (tests et démo).

![Menu](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F31%2F2026%2F11%2Fui-menu-dcc146c5.png?alt=media&token=33336c64-cbb6-4901-bbfc-6ff37c8ab03b)
![HUD](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F31%2F2026%2F11%2Fui-game-1280-54d93dcc.png?alt=media&token=ac57b345-185e-4e4a-9372-57d9fed9d337)

### Limites de la vague 3

- FPS matériels non mesurés (SwiftShader) ; validation GPU et stabilité mémoire
  en #24.
- Durée visuelle du jour rapide (~2,47 s à 1×) : facteur d'échelle à ajouter.
- Picking industrie/gare pas encore exposé par le rendu, panneaux prêts.
- Chargement, multijoueur, volumes et anglais explicitement désactivés.

## 16. Moteur réel (PR #70–#72)

Le frontend peut maintenant lire le vrai moteur OpenTTD :

- `?engine=wasm` charge le module, décode la carte OTM1 et mappe les entités ;
- le mock reste le défaut pour la démo vivante (véhicules) et le développement ;
- une pastille indique le moteur actif ; les options non supportées déclenchent
  un avertissement visible ;
- tailles 128/256/512 ; UI et rendu inchangés.

État réel d'une partie neuve : carte OpenTTD authentique (villes, industries,
rivières), une entreprise locale, **aucune IA, aucun véhicule, aucune gare**
tant que #60/#11 ne sont pas livrés. `save/load` et les commandes renvoient une
erreur explicite.

Performances navigateur (SwiftShader) : snapshot 0,44 ms (128) / 1,6 ms (256),
`step(30)` 0,3 / 0,7 ms, mémoire 32 Mio. Sur Pages, les artefacts viennent de la
release `engine-latest`.

![Moteur OpenTTD réel](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F13%2F2026%2F11%2Fwasm-128-f483375e.png?alt=media&token=df7e60ba-2412-4013-8d4a-8c4f88407c76)

## 17. Mode construction (#27)

- Outils **Routes** et **Rails** actifs dans la barre du bas.
- Clic simple = une tuile ; drag A→B = tracé en L (axe dominant, `options.axis`).
- Fantôme vert/rouge, coût et motif d'invalidité en français.
- `buildRules` partagé : route 120 £/tuile, rail 400 £/tuile, démolition
  40 £/tuile, terrassement 80 £ par demi-niveau, 128 tuiles max, pente max
  0,5 tuile.
- `Game.issueCommand` route vers le moteur solo ou `NetSession.issue` en réseau.
- Échap quitte l'outil, clic droit pendant le drag annule le tracé, Ctrl+Z
  démolit le dernier tronçon.
- En placement, le clic gauche appartient à l'outil ; pan au milieu, orbite au
  droit ou Alt+gauche.
- Gares/dépôts/signaux/ponts/tunnels : #28 ; véhicules : #29.
- Les commandes sont également exécutées par le moteur OpenTTD réel (#11) ; le
  message de résultat du pont apparaît en news/toast.
- **Voies 3D** (#114) : `TrackLayer` construit chaussée surélevée, bordures et
  marquages ; ballast, traverses et deux files de rails ; courbes et croisements
  inférés par voisinage/`trackBits`. Géométrie par chunk, LOD proche, anti
  z-fighting, nuit. Un seul draw call par chunk.
- **Gares** : rail multi-tuiles (quais 1–8, longueur 1–16, orientation,
  passage) ou routière ; **dépôts** route/rail ; **signaux** bloc.
- Barre d'options contextuelle, rotation `R`, fantômes multi-tuiles, quais,
  flèche d'orientation et poteau de signal ; coûts d'aperçu (gare rail
  650 £/tuile, gare route 480 £, dépôt rail 720 £, dépôt route 520 £, signal
  320 £).
- `SignalLayer` affiche une pastille rouge/verte cosmétique : l'état réel n'est
  pas encore exposé par le protocole.
- Ctrl+Z annule gares/dépôts ; les signaux ne sont pas annulables (la démolition
  arracherait la voie).
- Pas de modèle 3D dédié gare/dépôt pour l'instant ; les tuiles changent de
  type/couleur.

![Fantôme de route](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F27%2F2026%2F11%2F27-ghost-road-dfa85db4.png?alt=media&token=21757248-c1da-4076-aa9b-94465a7f67f3)
![Route construite](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F27%2F2026%2F11%2F27-road-built-f27ae0b0.png?alt=media&token=ec070279-2568-4193-8b4d-1bbf0c737756)

## 18. Véhicules (#29)

- Clic sur un dépôt → panneau dépôt : catalogue filtré route/rail (coût,
  capacité, vitesse, entretien), achat, véhicules sur place.
- Panneau véhicule : type, vitesse, cargaison, statut, bénéfice, âge,
  démarrer/arrêter/vendre.
- Éditeur de tournée : ajout de gare/dépôt par clic carte, liste ordonnée,
  suppression, montée/descente (24 ordres max).
- Commandes `vehicle.buy|sell|start|stop|order` via `Game.issueCommand` ; le
  mock applique trésorerie, ordres, itinéraire L, chargement/revenus.
- `DepotLayer` : auvent instancié, 1 draw call, piloté par `snapshot.depots`.
- Dépôts réels : `snapshot.depots` (id de pool stable, type, tuile, direction),
  panneau ouvert par id, achat `depotId`, ordres `target:id`. L'ancien encodage
  mock (`trackBits`, id synthétique) est supprimé des chemins UI.
- Refit et ordres avancés (plein chargement, transfert, conditions) non faits ;
  le catalogue de modèles mock reste à aligner sur les mots-clés du pont.

![Panneau dépôt](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F29%2F2026%2F11%2Fdepot-panel-d30fd73b.png?alt=media&token=40f76366-51d7-4152-8afc-571ae80969cd)
![Panneau véhicule](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F29%2F2026%2F11%2Fvehicle-started-aa384789.png?alt=media&token=635ba700-7077-4d84-bccb-741fafcff5bd)

## 19. Menu vivant (#131)

- Le menu principal n'est plus un fond statique : une partie mock autonome
  (3 IA, villes, industries, véhicules) tourne derrière l'interface.
- `AttractScene` possède son **propre canvas WebGL** et son propre contexte,
  pour ne jamais réutiliser celui de la session de jeu. Il est détruit au
  démarrage d'une partie et recréé au retour au menu ; `WEBGL_lose_context`
  évite d'empiler les contextes.
- Qualité plafonnée à `medium`, ~30 fps (15 fps sous modale), aucun HUD, son ou
  input. `prefers-reduced-motion` désactive complètement la démo.
- Menu en colonne vitrée à gauche ; caméra orbitale décalée pour laisser la
  ville à droite de la colonne ; lumière dorée fixe (phase 0,42) pour la démo.
- Toutes les modales de menu utilisent `backdrop-filter: blur(16px)` + voile
  sombre au-dessus de la scène.
- Graine fixe 99 (override QA `?attractSeed=…`).
- Le cycle jour/nuit de la démo tourne sur 300 s ; il est indépendant du
  calendrier moteur, comme en jeu.

![Menu avec simulation](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F131%2F2026%2F11%2Fmenu-attract-wide-3db8d0d1.png?alt=media&token=eece591b-8a6a-4994-85ef-5aeb16160dc9)
![Modale floutée](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F131%2F2026%2F11%2Fmenu-final-modal-f6a032a0.png?alt=media&token=6b06e0ca-5d81-4360-ad81-baf3b97fc33c)

## 20. Terrain et eau (#118)

- Les couleurs de sommets sont écrites en **linéaire** (`hexToLinearRgb`) : injecter des octets sRGB dans un `BufferAttribute` de couleur lavait l'herbe en beige.
- Palette tempérée : herbe `#677a50`, pré `#748b59`, altitude `#606f50`, sol forestier `#38532f`, terre `#6b5638`, roche `#74766b`, sable `#cdb488`.
- Passe de tonalité : saturation d'herbe mesurée ~47 % après éclairage, houppiers plus sombres que le sol.
- Transitions herbe → terre → roche par pente/altitude, sable sec/mouillé près de l'eau, micro-relief procédural.
- `waterSurface.ts` : profondeur simulée par distance à la côte, houle, clapot, écume, Fresnel/spéculaire, teinte turquoise → bleu nuit.
- Anti z-fighting : surface au-dessus du lit, `depthWrite: false`, `polygonOffset`, `renderOrder 2`.
- Budgets inchangés : 2 triangles/tuile, 69 696 sommets en 256², 160 draw calls, 60 fps medium.

## 21. Atmosphère et vie (#119)

- `AtmosphereLayer` centralise ciel gradué + halo solaire, nuages, oiseaux, papillons, halos de gare/ville la nuit, pluie/neige optionnelles, poussière de chantier.
- Tous les systèmes en `THREE.Points` à capacité fixe : low 0 particule, medium 584 max, high 1 144 max ; 3–4 draw calls.
- Vapeur de locomotive et fumée d'industrie ; vent sur la végétation via shader.
- `WorldView` câble nuit/qualité/construction/reduced-motion ; aucune allocation par frame, `dispose()` complet.
- Météo en debug (`world.atmosphere.setWeather('rain'|'snow')`), désactivée par défaut.

## 22. Caméra cinématique et mode photo (#121)

- `cameraMath` : FOV borné 30–68°, vitesse 0,4–2,5×, hauteur bornée.
- Intro de ~4,2 s au lancement d'une nouvelle partie solo, skip clic/touche, désactivable, jamais sous reduced-motion/réseau/sauvegarde.
- `PhotoMode` : pause, UI masquée, presets carte/rue/train, capture PNG téléchargée, restauration de la pause et de l'UI.
- Touches : **P** (photo), **1/2/3** (presets), **C** (capture), **P/Échap** (sortie).
- Tests unitaires + scénario E2E `photo-mode` (10 vérifications, PNG > 10 ko).

## 23. UI verre et i18n (#120)

- Tokens de surface/ombre/durée, panneaux verre, liseré dégradé, menu numéroté 01–05.
- Écran de chargement avec marque, halo, progression chiffrée et annulation accessible.
- HUD, minimap, barre d'outils, toasts, panneaux dépôt/véhicule/sélection alignés.
- Responsive 900/720/520 px, hauteurs 640/460 px, zoom 200 %, `forced-colors`.
- i18n FR/EN étendu ; transitions ≤ 250 ms hors fondus ambiants, reduced-motion respecté.
