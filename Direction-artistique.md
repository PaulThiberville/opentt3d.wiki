# Direction artistique

## Vision

**Un diorama low-poly vivant, vu à hauteur de train.** On ne cherche pas le
photoréalisme : on cherche une image immédiatement reconnaissable, chaleureuse et
cinématographique, où chaque mouvement raconte une histoire (un train qui file,
une ville qui s'allume, une grue qui fume).

Trois mots : **lisible, vivant, cinématographique**.

## Piliers

### 1. Lisibilité avant tout

- Les routes, rails, véhicules, gares et industries doivent être identifiables
  en une fraction de seconde, même en vue carte.
- Les couleurs d'entreprise restent distinctes ; les détails sombres (vitres,
  châssis) ne sont jamais noyés par la livrée.
- L'UI ne doit jamais masquer le monde : panneaux translucides, marges.

### 2. Lumière cinématographique

- Soleil chaud, ombres douces bleutées, ciel dégradé, brume de profondeur.
- Bloom discret sur les lumières, vitres et phares ; pas de halo permanent.
- Color grading chaud/froid selon l'heure, vignette légère.
- Tilt-shift/DOF très léger pour l'effet maquette, désactivable.

### 3. Matières riches

- Asphalte, ballast, traverses, métal, bois, tuiles, verre : chaque surface a
  une rugosité et une variation.
- Usure et salissure procédurales déterministes, jamais répétitives au premier
  regard.
- Fenêtres émissives la nuit, toits et façades variés.

### 4. Monde vivant

- Vent dans les arbres, ondulations de l'eau, fumée de cheminées, vapeur de
  locomotive, poussière de construction, oiseaux, lumières de ville.
- Les véhicules laissent une impression de vitesse et de poids.
- Le cycle jour/nuit change l'ambiance sans casser la lisibilité.

### 5. Cohérence UI / 3D

- Même palette, mêmes accents, mêmes transitions.
- Icônes et minimap au niveau du rendu 3D.
- Le menu et l'écran de chargement donnent déjà le ton.

## Palette

| Rôle | Teinte |
|---|---|
| Herbe | vert chaud, variations jaune/olive |
| Eau | bleu profond, écume claire |
| Pierre/roche | gris chaud, ocre |
| Routes | asphalte gris bleuté, marquages ivoire |
| Rails | ballast brun-gris, acier froid |
| UI | fond nuit bleu-vert, accents menthe/cuivre |
| Entreprises | couleurs OpenTTD, désaturées pour l'intégration |

## Budgets et presets

| Élément | Low | Medium | High |
|---|---|---|---|
| PostFX | aucun/faible | bloom + SMAA + vignette | bloom + AO + DOF + grading |
| Ombres | basse résolution | 1 cascade douce | 2 cascades |
| Végétation | 50 % | 100 % | 100 % + vent |
| Eau | simple | vagues + écume | reflets + écume |
| Particules | minimales | fumée/oiseaux | météo légère |
| Cible | 60 fps | 60 fps | 45–60 fps |

## Plan de production

1. **Post-processing & lumière** (#116) — bloom, AO, SMAA, grading, ombres.
2. **Matières & livrées** (#117) — PBR low-cost, variations, vitres.
3. **Voies 3D** (#114) — asphalte, marquages, ballast, rails.
4. **Terrain & eau** (#118/#122) — skin procédural à budget constant,
   normales lissées, micro-relief, falaises, écume, reflets.
5. **Atmosphère & vie** (#119) — ciel, nuages, oiseaux, fumée, météo.
6. **UI polish** (#120) — verre, transitions, menu.
7. **Caméra & mode photo** (#121) — intro, tilt-shift, captures.

## Capture signature

La référence de validation est une vue aérienne au crépuscule :

- une ville en contrebas avec fenêtres allumées ;
- un train vapeur sur une voie en courbe, panache de fumée ;
- une rivière avec reflets et écume ;
- brume légère, soleil bas, ombres longues ;
- UI masquée ou minimale, mode photo.

Cette capture doit être reproductible (seed/caméra documentés) et servir de
comparaison avant/après.

## État actuel

- Modèles véhicules/bâtiments/industries détaillés en code Three.js.
- Audio procédural, cycle jour/nuit, ombres de base.
- Post-processing, matières riches, voies 3D, terrain/eau et atmosphère en cours
  (issues #114–#121).

![Véhicules détaillés](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F104%2F2026%2F11%2Fmodels-all-69bf89ca.png?alt=media&token=bcb10f4f-1b31-4e06-804c-72e02916e17f)
![Ville détaillée](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F106%2F2026%2F11%2Fafter-city-0af36d35.png?alt=media&token=93ef96a8-61fd-4138-b96a-5b8da31e66d9)
