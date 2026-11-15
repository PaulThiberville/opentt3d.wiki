# Release v0.1.0 — Socle de base global

**Date** : novembre 2026 · **Statut** : release de fondation, pas un MVP.

## Ce que cette release démontre

La chaîne complète du projet fonctionne de bout en bout :

1. **Moteur** — OpenTTD 15.3 compilé en WebAssembly headless, déterministe,
   configurable, avec snapshot binaire, commandes, IA minimale et save/load.
2. **Rendu** — monde 3D Three.js : terrain, eau, villes, industries, végétation,
   véhicules, cycle jour/nuit, caméra et picking.
3. **Interaction** — construction routes/rails/gares/dépôts/signaux, achat et
   ordres de véhicules, HUD, minimap, écrans.
4. **Persistance** — sauvegardes locales IndexedDB, autosave, export/import.
5. **Réseau** — transport P2P, lobby, lockstep, join tardif et transfert de
   sauvegarde ; mode local multi-onglets.
6. **Documentation** — wiki complet, guides utilisateur et démo publique.

## Démo

- Mock : <https://paulthiberville.github.io/opentt3d/>
- Moteur réel : <https://paulthiberville.github.io/opentt3d/?engine=wasm&autostart=1&size=128&quality=low>

## Ce qui est réellement jouable

- partie solo en bac à sable avec le moteur OpenTTD réel ;
- construction d'un réseau routier/ferroviaire simple ;
- achat de bus/camions/trains, tournées et revenus ;
- sauvegarde/chargement et reprise ;
- multijoueur P2P local à 2–3 joueurs, avec join en cours.

## Ce qui n'est pas encore là

- **une entreprise par joueur** en réseau (#99) ;
- audio (#33) ;
- ponts et tunnels, signaux avancés, refit, ordres conditionnels ;
- IA complète (une ligne de bus volontairement minimale) ;
- campagne, NewGRF, mobile/tactile ;
- validation GPU matérielle (#24) et E2E Trystero (#40).

## Pourquoi « socle » et pas « MVP »

Un MVP supposerait une boucle de jeu complète et confortable pour un nouveau
joueur. Ici, toutes les **briques techniques** sont posées et démontrées, mais
le contenu et la finition ne suffisent pas encore. La v0.1.0 sert à :

- figer une base stable et documentée ;
- permettre des démos et des tests ;
- prioriser le MVP v0.2.0.

## Validation de la release

- `npm test` : suite complète (435+ tests avec artefacts WASM).
- `npm run build` : build de production.
- Démo Pages chargée en Chrome headless, mock et WASM.
- Partie réelle : construction d'une route via l'UI et le pont.
- Réseau local : 2–3 onglets, join tardif, hashes identiques.
- Sources et artefacts moteur disponibles (GPL).

## Limites connues et suites

Voir [Roadmap](Roadmap), [FAQ](FAQ) et [Dépannage](Depannage). Les priorités
post-release sont : entreprises par joueur, audio, ponts/tunnels, signaux
avancés, IA, E2E navigateur et performance GPU.
