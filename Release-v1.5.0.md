# OpenTT3D 1.5.0 — parité gameplay cœur

**Date de sortie** : 16 novembre 2026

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

![Bâtiments et ville](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F177%2F2026%2F11%2Fafter-jour-proche-abd5e8af.png?alt=media&token=ad7b6f58-b8f0-4699-bc8c-eedfbf53ba82)
![Mobilier urbain](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F177%2F2026%2F11%2Fprops-jour-394f3ff4.png?alt=media&token=3b206712-4de3-4138-9fc8-907d450d8557)
![Signaux et caténaires](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F156%2F2026%2F11%2F01-signals-catenary-d8736470.png?alt=media&token=5d45acc3-9254-4756-b271-a81aa122be18)
![Ponts](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F154%2F2026%2F11%2F154-after-77e195c1.png?alt=media&token=71455421-64b7-455b-a3c5-40f47253967f)
![Classement IA](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F168%2F2026%2F11%2Fopentt3d-168-ranking-final-8cd6202d.png?alt=media&token=83b60b1c-021e-49b1-bbb7-2b880709487a)
![Désastre](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F168%2F2026%2F11%2Fopentt3d-168-disaster-live-de931a57.png?alt=media&token=4edd6c1e-7c1d-44ef-b6de-388c98f67e4f)
![Rapports groupes](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F163%2F2026%2F11%2F03-reports-groups-desktop-76eb557a.png?alt=media&token=5d27fdd2-9a63-4f68-93e3-b6548c3b98d7)
![Vignettes dépôt](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F180%2F2026%2F11%2Fdepot-desktop-d02e1eb8.png?alt=media&token=8b07c742-a25f-4b10-969c-2dcb266ffd0d)

## Limites connues

- NewGRF, GameScript/NoAI API et éditeur de scénario restent en v2.0.
- Delta de carte (#69) et validation CI du build moteur (#59) restent ouverts.
- IA OpenTTD réelle volontairement simple ; niveaux modulant le rythme.
- Désastres détaillés simulés par le mock ; WASM expose les véhicules de désastre.
- Binaires Windows/Linux produits par workflow manuel.
