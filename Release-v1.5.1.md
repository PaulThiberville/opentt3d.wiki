# OpenTT3D 1.5.1 — correctifs

**Date de sortie** : 16 novembre 2026

Correctifs de la v1.5.0.

## Corrigé

- **Ponts crédibles** (#201) : obstacle réel obligatoire, approche plane, rampes continues, piles eau/vallée, IA limitée.
- **Routes sans dévers** (#202) : chaussée horizontale en largeur, pente longitudinale, continuité carrefours.
- **Véhicules sur leur infrastructure** (#203) : A* contraint, ordres validés, passages à niveau.
- **Rives et niveaux d’eau** (#204/#205) : couronne de berge, écume, composantes unifiées, parois d’écluse.
- **Bâtiments alignés** (#206) : gares centrées, quais alignés, picking par tuile d’instance.

## Validation

- 1 184 tests (+1 scénario conditionnel en attente).
- 9 scénarios E2E, dont road-slope.
- perf:quick 107/107.
- Moteur WASM reconstruit et validé.

## Captures

![Ponts](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F201%2F2026%2F11%2F201-apres-pont-ferroviaire-rampes-5a77861c.png?alt=media&token=4dd36a5c-28a9-4105-a10e-aca0b18c4a2e)
![Routes](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F202%2F2026%2F11%2Fafter-road-slope-side-7d3cbed4.png?alt=media&token=2ddad438-a849-4d2c-8788-c6e4e5588471)
![Eau](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F204%2F2026%2F11%2F205-apres-niveaux-connectes-dc551bad.png?alt=media&token=386621ff-19bc-4c13-86d4-88b2d8345265)
![Gare](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F206%2F2026%2F11%2F206-after-gare-ferroviaire-1b6db3f2.png?alt=media&token=02ff359f-ef79-4dc1-8f6b-6317b791b039)
