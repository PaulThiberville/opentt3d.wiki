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

- Archétypes low-poly instanciés, variation déterministe par identifiant.
- Une ville de 2 000 habitants doit rester lisible : regrouper les petites
  maisons en volumes, LOD par distance.
- Industries : silhouette reconnaissable (cheminées, silos, mines), animations
  légères.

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
- Cycle jour/nuit aligné sur la date de jeu ; lumières de ville la nuit.
- Échelle légèrement héroïque des véhicules pour la lisibilité.
- Palette par entreprise respectant les couleurs OpenTTD.

## 10. Qualité et performance

| Preset | Ombres | Eau | Végétation | PostFX | DPR |
|---|---|---|---|---|---|
| Low | non | simple | 50 % | non | 1 |
| Medium | 1 cascade | animée | 100 % | léger | ≤ 1,5 |
| High | 2 cascades | animée + écume | 100 % + vent | bloom/AO | ≤ 2 |

Objectifs :

- 60 fps en medium sur laptop récent, carte 256×256 peuplée.
- Aucun pic > 25 ms lors d'un déplacement rapide.
- Instancing systématique ; aucun objet recréé par frame.
- `dispose()` complet : géométries, matériaux, textures, listeners.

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

- 1 draw call par modèle de véhicule (5 max), 2 par ville, 2 pour la
  végétation, 1 par chunk de terrain/eau.
- ~100 draw calls et ~370 k triangles en vue carte 256×256, 9 000 arbres.
- Instancing et pools : aucun objet recréé par frame.

### Paramètres d'URL

`?seed=1337&size=256&quality=low|medium|high` (taille bornée 96–384).
En développement, `window.__opentt3d = { game, world, renderer, engine }`.

### Limites connues

- Mock uniquement ; l'adaptateur WASM arrive avec M1/M2.
- Pente mock simplifiée (0..4), deltas de carte envoyés en entier puis diffés par
  chunk côté rendu.
- Wagons de train fusionnés (pas d'articulation).
- Picking sans test de profondeur entre catégories.
- FPS à confirmer sur GPU matériel (mesures initiales en SwiftShader).
- Pas encore de cycle jour/nuit ni de panneaux industries.
