# OpenTT3D 1.5.0 — parité gameplay cœur

**Date de sortie** : à compléter

## En bref

La v1.5 comble les mécaniques de gameplay manquantes par rapport à OpenTTD :
infrastructures complètes, signaux réels, ordres avancés, économie d'entreprise,
IA concurrentes, désastres optionnels et interface tactile.

## Nouveautés

### Construire
- Ponts et tunnels routiers/ferroviaires, matériaux, portées, pentes, coûts.
- Terrassement, arbres, canaux, écluses, aqueducs, passages à niveau.
- Signaux block, path, entrée, sortie, combiné, bidirectionnels.
- Types de rail, monorail, maglev, électrification, caténaires, conversion.

### Exploiter
- Refit de cargaison, capacité et coût.
- Ordres plein chargement, transfert, déchargement, sans chargement,
  conditionnels, saut, partage et duplication.
- Horaires, autostart.
- Fiabilité, pannes, service, autoreplace, groupes de véhicules.

### Économie et monde
- Prêts, intérêts, valeur, faillite, inflation, difficulté.
- Autorité locale, publicité, financement de routes/bâtiments, subventions.
- Chaînes de cargos complètes, production dynamique, taux de service.
- IA concurrentes, classement, désastres optionnels.

### Interface et plateformes
- Rapports finances/véhicules/statistiques.
- Sélecteur de moteur mock/WASM.
- HUD tactile, pinch/zoom, panneaux plein écran.
- i18n FR/EN complet, y compris réseau.
- Desktop macOS/Windows/Linux via workflow manuel.

### Rendu
- Terrain reverdi, eau sous le terrain, décor hors-limites.
- Bâtiments variés, mobilier urbain.
- Raccords de route aux carrefours.
- Poussière de construction discrète.
- Vignettes 3D des véhicules au dépôt.

## Captures

À compléter.

## Limites connues

- NewGRF, GameScript/NoAI API et éditeur de scénario restent en v2.0.
- Delta de carte (#69) et validation CI du build moteur (#59) restent ouverts.
- IA OpenTTD réelle volontairement simple ; niveaux modulant le rythme.
- Désastres détaillés simulés par le mock ; WASM expose les véhicules de désastre.
- Binaires Windows/Linux produits par workflow manuel.
