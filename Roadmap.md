# Roadmap

Le projet est découpé en six jalons. Chaque jalon correspond à un milestone
GitHub ; les issues sont les unités de travail déléguées aux agents. Les numéros
sont cliquables vers le suivi.

| Jalon | Objectif | Critère de sortie | État |
|---|---|---|---|
| **M0 — Fondations** | Repo, CI, wiki, contrats, licence | Base saine, backlog prêt, agents autonomes | ✅ terminé |
| **M1 — Moteur headless WASM** | OpenTTD déterministe pilotable depuis JS | 10 000 ticks identiques, snapshot 256×256, 30 ticks/s | 🔄 en cours |
| **M2 — Monde 3D** | Terrain, villes, véhicules, caméra | Carte réelle rendue à 60 fps | ⏳ à venir |
| **M3 — Jeu et UI** | Construire, acheter, ordonner, gérer | Partie solo complète | ⏳ à venir |
| **M4 — Multijoueur P2P** | Lockstep, lobby, reprise | 2–4 joueurs sans serveur de jeu | ⏳ à venir |
| **M5 — Release** | Pages, PWA, desktop, docs | v0.1.0 — socle publié ; MVP visé en v0.2.0 | 🔄 en cours |

## M0 — Fondations ✅

- [#1](https://github.com/PaulThiberville/opentt3d/issues/1) — [EPIC] Fondations du projet
- [#2](https://github.com/PaulThiberville/opentt3d/issues/2) — Activer GitHub Pages et valider le déploiement
- [#3](https://github.com/PaulThiberville/opentt3d/issues/3) — Compléter le wiki
- [#4](https://github.com/PaulThiberville/opentt3d/issues/4) — Qualité : ESLint, Prettier, tests du protocole
- [#5](https://github.com/PaulThiberville/opentt3d/issues/5) — ADR-0001 : TypeScript + Vitest + structure
- [#6](https://github.com/PaulThiberville/opentt3d/issues/6) — ADR-0002 : stratégie fork OpenTTD

## M1 — Moteur headless WASM 🔄

- [#7](https://github.com/PaulThiberville/opentt3d/issues/7) — [EPIC] Moteur OpenTTD headless en WebAssembly
- [#8](https://github.com/PaulThiberville/opentt3d/issues/8) — ✅ Spike : build Emscripten dédié + harness Node
- [#9](https://github.com/PaulThiberville/opentt3d/issues/9) — ✅ Pont C++ : cycle de vie (init, newgame, step, shutdown)
- [#10](https://github.com/PaulThiberville/opentt3d/issues/10) — ✅ Pont C++ : snapshot monde v1 (carte binaire + entités)
- [#11](https://github.com/PaulThiberville/opentt3d/issues/11) — ✅ Pont C++ : commandes de construction et véhicules
- [#12](https://github.com/PaulThiberville/opentt3d/issues/12) — 🔄 Déterminisme : hash et save/load vérifiés, rejeu à faire
- [#13](https://github.com/PaulThiberville/opentt3d/issues/13) — ✅ Packaging WASM : loader et bascule du frontend
- [#14](https://github.com/PaulThiberville/opentt3d/issues/14) — ✅ Performance moteur (2 000 ticks en 16 ms, 32 Mio)
- [#59](https://github.com/PaulThiberville/opentt3d/issues/59) — CI moteur WASM, cache 1 h et artefacts
- [#60](https://github.com/PaulThiberville/opentt3d/issues/60) — ✅ Configuration de partie et erreurs fatales
- [#61](https://github.com/PaulThiberville/opentt3d/issues/61) — ✅ Sauvegarde/chargement mémoire du moteur
- [#69](https://github.com/PaulThiberville/opentt3d/issues/69) — Delta de carte par rectangles sales

## M2 — Monde 3D

- [#15](https://github.com/PaulThiberville/opentt3d/issues/15) — [EPIC] Rendu 3D du monde
- [#16](https://github.com/PaulThiberville/opentt3d/issues/16) — Scène Three.js : renderer, boucle, resize, qualité
- [#17](https://github.com/PaulThiberville/opentt3d/issues/17) — Terrain 3D : chunks, pentes, côtes, eau
- [#18](https://github.com/PaulThiberville/opentt3d/issues/18) — ✅ Villes, industries et bâtiments
- [#19](https://github.com/PaulThiberville/opentt3d/issues/19) — ✅ Véhicules 3D : instanciation et interpolation
- [#20](https://github.com/PaulThiberville/opentt3d/issues/20) — ✅ Végétation et props instanciés
- [#21](https://github.com/PaulThiberville/opentt3d/issues/21) — ✅ Caméra 3D et contrôles
- [#22](https://github.com/PaulThiberville/opentt3d/issues/22) — ✅ Picking, survol et sélection
- [#23](https://github.com/PaulThiberville/opentt3d/issues/23) — ✅ Éclairage, ciel et cycle jour/nuit
- [#24](https://github.com/PaulThiberville/opentt3d/issues/24) — 🔄 Performance rendu : budgets mesurés GPU (M4), LOD/dispose/carte WASM restants — [[Performance-rendu]]
- [#103](https://github.com/PaulThiberville/opentt3d/issues/103) — [EPIC] Assets 3D procéduraux Three.js
- [#104](https://github.com/PaulThiberville/opentt3d/issues/104) — Bibliothèque de modèles Three.js, budgets et tests
- [#105](https://github.com/PaulThiberville/opentt3d/issues/105) — Modèles 3D procéduraux des véhicules
- [#106](https://github.com/PaulThiberville/opentt3d/issues/106) — ✅ Modèles 3D des bâtiments, gares et dépôts
- [#107](https://github.com/PaulThiberville/opentt3d/issues/107) — ✅ Modèles 3D des industries
- [#108](https://github.com/PaulThiberville/opentt3d/issues/108) — Intégration des modèles, instancing, couleurs et LOD

## M3 — Jeu et UI

- [#25](https://github.com/PaulThiberville/opentt3d/issues/25) — [EPIC] Jeu et interface
- [#26](https://github.com/PaulThiberville/opentt3d/issues/26) — ✅ HUD principal tycoon
- [#27](https://github.com/PaulThiberville/opentt3d/issues/27) — ✅ Outils de construction routière et ferroviaire
- [#28](https://github.com/PaulThiberville/opentt3d/issues/28) — ✅ Gares, dépôts et signaux (ponts/tunnels hors périmètre)
- [#29](https://github.com/PaulThiberville/opentt3d/issues/29) — ✅ Achat, gestion et ordres de véhicules (UI mock)
- [#90](https://github.com/PaulThiberville/opentt3d/issues/90) — ✅ Dépôts réels et ids dans le snapshot
- [#30](https://github.com/PaulThiberville/opentt3d/issues/30) — Panneaux villes et industries
- [#31](https://github.com/PaulThiberville/opentt3d/issues/31) — ✅ Écrans : menu, nouvelle partie, chargement, paramètres, fin
- [#32](https://github.com/PaulThiberville/opentt3d/issues/32) — ✅ Sauvegarde et chargement locaux
- [#33](https://github.com/PaulThiberville/opentt3d/issues/33) — ✅ Audio procédural

## M4 — Multijoueur P2P

- [#34](https://github.com/PaulThiberville/opentt3d/issues/34) — [EPIC] Multijoueur P2P
- [#35](https://github.com/PaulThiberville/opentt3d/issues/35) — Transport P2P : Trystero + local
- [#36](https://github.com/PaulThiberville/opentt3d/issues/36) — Lobby, annuaire Nostr, invitations
- [#73](https://github.com/PaulThiberville/opentt3d/issues/73) — ✅ UI multijoueur : lobby et lockstep local
- [#37](https://github.com/PaulThiberville/opentt3d/issues/37) — Lockstep : commandes, hash, resynchronisation
- [#38](https://github.com/PaulThiberville/opentt3d/issues/38) — ✅ Rejoindre en cours de partie et transfert de sauvegarde
- [#39](https://github.com/PaulThiberville/opentt3d/issues/39) — Robustesse : déconnexion, migration d'hôte, NAT
- [#40](https://github.com/PaulThiberville/opentt3d/issues/40) — Tests E2E multijoueur multi-onglets
- [#93](https://github.com/PaulThiberville/opentt3d/issues/93) — ✅ Lockstep réseau avec le moteur WASM réel
- [#92](https://github.com/PaulThiberville/opentt3d/issues/92) — ✅ UI : rejoindre une partie en cours et autoriser un pair
- [#99](https://github.com/PaulThiberville/opentt3d/issues/99) — Attribuer une entreprise OpenTTD par joueur

## M5 — Release

- [#41](https://github.com/PaulThiberville/opentt3d/issues/41) — [EPIC] Release et polish
- [#42](https://github.com/PaulThiberville/opentt3d/issues/42) — Pages + PWA installable
- [#43](https://github.com/PaulThiberville/opentt3d/issues/43) — ✅ Build desktop Electron
- [#44](https://github.com/PaulThiberville/opentt3d/issues/44) — i18n FR/EN et accessibilité
- [#45](https://github.com/PaulThiberville/opentt3d/issues/45) — Tests E2E solo et captures
- [#46](https://github.com/PaulThiberville/opentt3d/issues/46) — ✅ Documentation utilisateur
- [#47](https://github.com/PaulThiberville/opentt3d/issues/47) — Release v0.1

## Règles de priorisation

1. **Débloquer** : un spike ou un contrat passe avant les fonctionnalités qui en
   dépendent.
2. **Vertical d'abord** : mieux vaut un chemin complet (boot → carte → un
   véhicule → une commande → réseau) qu'une couche parfaite isolée.
3. **Déterminisme non négociable** : aucune fonctionnalité réseau ne contourne
   le hash et le rejeu.
4. **Pas de backend** : toute proposition introduisant un serveur applicatif est
   refusée par défaut.
5. **Documentation** : une fonctionnalité n'est terminée que si le wiki est à
   jour.
