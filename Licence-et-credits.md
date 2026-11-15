# Licence et crédits

## Licence du projet

OpenTT3D est distribué sous **GPL-2.0-or-later**. Le texte complet est dans
[`LICENSE`](https://github.com/PaulThiberville/opentt3d/blob/develop/LICENSE).

Ce choix découle de l'utilisation du moteur OpenTTD (GPL-2.0) et des assets
OpenGFX (GPL-2.0) : l'ensemble distribué doit rester compatible GPL.

## Composants

| Composant | Usage | Licence |
|---|---|---|
| [OpenTTD](https://github.com/OpenTTD/OpenTTD) 15.3 | moteur de simulation compilé en WASM | GPL-2.0 |
| [OpenGFX](https://github.com/OpenTTD/OpenGFX) | baseset graphique libre | GPL-2.0 |
| OpenMSX (optionnel) | musique libre | GPL-2.0 |
| [Three.js](https://threejs.org/) | rendu 3D | MIT |
| [Trystero](https://github.com/dmotz/trystero) | transport P2P WebRTC/Nostr | MIT |
| [nostr-tools](https://github.com/nbd-wtf/nostr-tools) | annuaire Nostr | MIT |
| [Vite](https://vitejs.dev/) | build frontend | MIT |
| [TypeScript](https://www.typescriptlang.org/) | langage | Apache-2.0 |
| [Vitest](https://vitest.dev/) | tests | MIT |
| Code et modèles OpenTT3D | frontend, pont, assets originaux | GPL-2.0-or-later |

## Absence d'assets propriétaires

OpenTT3D ne distribue **aucun** fichier original de Transport Tycoon Deluxe
(graphismes, sons, musiques, polices). Si un asset libre est ajouté, sa licence
et sa provenance doivent être documentées ici avant merge.

## Obligations de distribution

Toute distribution d'un build (web, desktop, release) doit :

1. inclure ou pointer vers les sources correspondantes : OpenTTD 15.3, les
   patches d'OpenTT3D, le pont, le frontend ;
2. conserver les notices de licence des composants ;
3. ne pas ajouter de restriction supplémentaire contraire à la GPL ;
4. rendre les scripts de build disponibles.

Les releases GitHub incluent les sources via le tag et les archives de build ;
le dépôt public reste la référence.

## Marques

OpenTTD et Transport Tycoon sont des marques de leurs propriétaires respectifs.
OpenTT3D est un projet indépendant, non affilié à OpenTTD ni à Chris Sawyer.

## Remerciements

Aux contributeurs d'OpenTTD, d'OpenGFX, de Three.js, de Trystero et de la
communauté open source qui rend ce projet possible.
