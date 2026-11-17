# OpenTT3D 1.5.4 — correctifs visuels et infrastructures

**Date de sortie** : 17 novembre 2026

Correctifs signalés par le propriétaire, vérifiés en jeu réel via CDP (mock et
moteur WASM).

## Corrigé

- **Nappes d’eau aplaties** (#242) : chaque composante d’eau 4-connexe sans
  écluse est rendue au niveau de surface le plus bas. Les cascades cubiques et
  les murs d’eau sont supprimés ; les écluses conservent un bajoyer de pierre et
  les berges sont recarvées au-dessus de la nouvelle surface.
  Limite assumée : là où OpenTTD avait plusieurs niveaux, le lit supérieur peut
  apparaître comme un canyon sec.
- **Ponts de nouveau posables** (#243) : `resolveBridgeSpan` recale les culées
  sur les berges de l’obstacle traversé, avec une tolérance d’un niveau entre
  rives et validation des rampes. Un lac non traversé par le geste reste refusé.
- **Vraie galerie de tunnel** (#244) : radier, parois, plafond, nervures,
  matériau intérieur obscur et raccord continu aux portails. Le véhicule est
  masqué entre les portails et roule au niveau du radier.
- **Abri de bus compact** (#245) : empreinte réduite à ~0,34 tuile, posé sur la
  bande de trottoir, chaussée libre ; picking et tests ajustés.
- **Flèches de sens unique** (#246) : deux flèches blanches par tuile sur le
  fantôme de construction, alignées sur le sens et sur la route posée.
- **Dépôts et bus** (#247) : les dépôts ne sont plus traversés par l’A* (sauf
  destination), la sortie se fait par la porte, les caps sont cardinaux et une
  seule arrivée est comptée par gare. La cargaison est conservée lors d’un
  passage au dépôt.
- **E2E solo fiabilisé** : la trésorerie est comparée sur un snapshot forcé
  après confirmation de la pause moteur, sans revenus fantômes.

## Validation

- 1 269 tests (+12 ignorés), lint, format, typecheck et build verts.
- 14 scénarios E2E verts, dont `bridge-243`, `tunnel-244`, `bus-stop-245`,
  `depot-247` et WASM.
- `perf:quick` : 107/107 vérifications.
- Moteur WASM inchangé depuis la v1.5.3 (aucune modification C++).

## Captures en jeu réel

| Pont | Tunnel |
|---|---|
| ![Pont posé](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F1.5.4%2F2026%2F11%2F01-bridge-243-aa98a40d.png?alt=media&token=e4e85a8b-1831-4b2f-a356-ebef2d3199dc) | ![Tunnel](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F1.5.4%2F2026%2F11%2F03-tunnel-244-wide-b1fa5d12.png?alt=media&token=4b5862eb-ce28-407b-ac4c-7e46312d48c6) |

| Abri de bus | Flotte au dépôt |
|---|---|
| ![Abri de bus](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F1.5.4%2F2026%2F11%2F01-bus-stop-after-9f3d6770.png?alt=media&token=9851df2a-4a67-4a56-b3a8-87b168439ff9) | ![Flotte](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F1.5.4%2F2026%2F11%2F03-depot-247-fleet-e018b320.png?alt=media&token=e186d03c-e38a-4d89-b332-5b3066e3b13f) |

Nappe aplatie (WASM, medium) :

![Nappe aplatie](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F242%2F2026%2F11%2Fwasm-medium-be399147.png?alt=media&token=36f66437-d276-4552-847e-ab9709fde934)
