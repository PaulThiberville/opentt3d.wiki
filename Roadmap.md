# Roadmap

Le projet est découpé en six jalons. Chaque jalon correspond à un milestone
GitHub ; les issues sont les unités de travail déléguées aux agents.

| Jalon | Objectif | Critère de sortie |
|---|---|---|
| **M0 — Fondations** | Repo, CI, wiki, contrats, licence | Une base saine, backlog prêt, agents autonomes |
| **M1 — Moteur headless WASM** | OpenTTD déterministe pilotable depuis JS | 10 000 ticks identiques, snapshot 256×256, 30 ticks/s |
| **M2 — Monde 3D** | Terrain, villes, véhicules, caméra | Carte réelle rendue à 60 fps |
| **M3 — Jeu et UI** | Construire, acheter, ordonner, gérer | Partie solo complète |
| **M4 — Multijoueur P2P** | Lockstep, lobby, reprise | 2–4 joueurs sans serveur de jeu |
| **M5 — Release** | Pages, PWA, desktop, docs | v0.1 publique |

## M0 — Fondations

- [EPIC] Fondations du projet
- Activer GitHub Pages et valider le déploiement depuis `main`
- Compléter le wiki : architecture, ADR, roadmap, guide agents
- Durcir la qualité : ESLint, Prettier et tests du protocole
- ADR-0001 : TypeScript + Vitest + structure du dépôt
- ADR-0002 : stratégie fork OpenTTD (sources, patches, licence)

## M1 — Moteur headless WASM

- [EPIC] Moteur OpenTTD headless en WebAssembly
- Spike : build Emscripten dédié + harness Node
- Pont C++ : cycle de vie (init, newgame, step, shutdown)
- Pont C++ : snapshot monde v1
- Pont C++ : commandes de construction
- Déterminisme : hash d'état et harness de rejeu
- Packaging WASM : navigateur/Node, mémoire
- Performance moteur : profilage et taille

## M2 — Monde 3D

- [EPIC] Rendu 3D du monde
- Scène Three.js : renderer, boucle, resize, qualité
- Terrain 3D : chunks, pentes, côtes, eau
- Villes, industries et bâtiments
- Véhicules 3D : instanciation et interpolation
- Végétation et props instanciés
- Caméra 3D et contrôles
- Picking, survol et sélection
- Éclairage, ciel et cycle jour/nuit
- Performance rendu : LOD, culling, budget frame

## M3 — Jeu et UI

- [EPIC] Jeu et interface
- HUD principal tycoon
- Outils de construction routière et ferroviaire
- Gares, dépôts, signaux, ponts et tunnels
- Achat, gestion et ordres de véhicules
- Panneaux villes et industries
- Écrans : menu, nouvelle partie, chargement, paramètres, fin
- Sauvegarde et chargement locaux
- Audio procédural

## M4 — Multijoueur P2P

- [EPIC] Multijoueur P2P
- Transport P2P : Trystero + local
- Lobby, annuaire Nostr, invitations
- Lockstep : commandes, hash, resynchronisation
- Rejoindre en cours de partie
- Robustesse : déconnexion, migration d'hôte, NAT
- Tests E2E multi-onglets

## M5 — Release

- [EPIC] Release et polish
- Pages + PWA installable
- Build desktop Electron
- i18n FR/EN et accessibilité
- Tests E2E solo et captures
- Documentation utilisateur
- Release v0.1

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
