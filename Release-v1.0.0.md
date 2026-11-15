# OpenTT3D 1.0.0 — notes de version

**Date de sortie** : 15 novembre 2026

## En bref

OpenTT3D 1.0 est un **Transport Tycoon en 3D** jouable dans le navigateur :
moteur OpenTTD 15.3 compilé en WebAssembly, rendu Three.js entièrement
procédural, multijoueur pair-à-pair sans serveur de jeu, sauvegardes locales,
PWA installable et application desktop optionnelle.

Jouer : <https://paulthiberville.github.io/opentt3d/>

## Points forts

### Moteur réel

- OpenTTD 15.3 + OpenGFX 8.0 headless en WebAssembly.
- Carte, villes, industries, entreprises IA, économie et véhicules réels.
- Déterminisme vérifié, hash d'état et rejeu.
- Pont multi-entreprises : **une entreprise par joueur** en réseau.

### Rendu 3D

- Terrain indexé à budget constant : normales lissées, couleurs linéaires,
  herbe tempérée, micro-relief, transitions herbe/terre/roche/sable.
- Eau par profondeur simulée : houle, clapet, écume de côte, transparence,
  reflets de Fresnel, anti z-fighting.
- Modèles 100 % code Three.js : véhicules, bâtiments, gares, dépôts, industries.
- Voies et routes en géométrie 3D, signalisation, dépôts.
- Matières PBR partagées, livrées, vitrages, lumières nocturnes.
- Post-processing : bloom, AO, grading, vignette, tilt-shift, AA adaptatif.
- Cycle jour/nuit visuel de 2 minutes, réglable et désactivable.
- Atmosphère : ciel gradué, nuages, oiseaux, papillons, halos nocturnes,
  fumée d'industrie, vapeur de locomotive, poussière de chantier.
- Menu vivant : simulation en fond et modales floutées.
- Intro cinématique de 4 s, désactivable, et **mode photo** (P) avec capture PNG.
- UI verre, i18n FR/EN, accessibilité clavier, responsive et zoom 200 %.

### Jeu

- Construction routes, rails, gares, dépôts, signaux bloc.
- Achat/vente de véhicules, tournées, démarrage/arrêt.
- HUD complet, minimap, actualités, sélection, panneaux.
- Sauvegardes IndexedDB, autosave, export/import.
- Interface FR/EN, accessibilité clavier, contrastes et reduced-motion.

### Multijoueur

- Salons P2P Trystero, invitations, annuaire Nostr, mode local deux onglets.
- Lockstep déterministe, resynchronisation et join tardif avec transfert d'état.
- Une entreprise par joueur, hôte et pairs alignés sur le même moteur.
- Heartbeat, pause coopérative explicite, migration d'hôte et relais configurables.
- Statistiques réseau dans le HUD (RTT, perte, retard de tour).

### Plateformes

- PWA installable, app shell hors ligne, mise à jour consentie.
- Desktop Electron macOS/Windows/Linux (builds manuels, non notariés).

## Captures

![Menu vivant](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2Frelease%2F2026%2F11%2Fmenu-attract-wide-76e3c912.png?alt=media&token=2f58c5bf-413d-47b7-b285-c4490b1170c5)

![Carte WASM en plein jour](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2Frelease%2F2026%2F11%2Flocal-day-86b55acc.png?alt=media&token=0208ce28-6699-42c4-bddf-8fbdf323e77d)

![Ville et gare](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F121%2F2026%2F11%2F02-photo-street-52f662fe.png?alt=media&token=616afa4f-50b6-4515-8fd1-b3491539cfb7)

![Mode photo, train](https://firebasestorage.googleapis.com/v0/b/agents-workspace-d1c91.firebasestorage.app/o/opentt3d%2F121%2F2026%2F11%2F03-photo-train-29630c96.png?alt=media&token=6717f915-3abc-4181-9cdd-736e52bff950)

## Installation

### Navigateur

Ouvrir la démo, puis « Installer » dans la barre d'adresse (Chrome/Edge) ou
« Sur l'écran d'accueil » (Safari iOS). Le premier chargement met l'app shell en
cache ; le moteur WASM est mis en cache après la première partie réelle.

### Desktop

Les paquets macOS/Windows/Linux sont publiés manuellement avec la release.
macOS est signé ad hoc (non notarié) : clic droit → Ouvrir. Windows n'est pas
signé : SmartScreen peut demander une confirmation.

## Limites connues

- Ponts, tunnels, signaux avancés et électrification non disponibles.
- Refit cargo, ordres conditionnels, plein chargement et transfert non faits.
- NewGRF, mods et éditeur de scénarios hors périmètre.
- Audio procédural, sans Doppler ni occlusion.
- Multijoueur testé en local et sur relais publics ; pas de matchmaking central.
- Mobile/tactile non optimisé.
- Parité graphique avec OpenTTD non visée : identité diorama low-poly assumée.

## Technique

- TypeScript strict, Vite, Three.js, Vitest, Playwright/CDP.
- Moteur reconstruit manuellement (`engine/scripts/build.sh`), artefacts publiés
  dans la release `engine-latest` et téléchargés par Pages.
- CI sur `develop` et PR ; `main` validé par Pages ; caches Actions ≤ 1 h.
- Aucun asset 3D binaire : géométries et matériaux générés en code.

## Crédits

OpenTTD (GPL-2.0), OpenGFX (GPL-2.0), Three.js (MIT), Vite, TypeScript,
Trystero, Electron. Voir [Licence et crédits](Licence-et-credits).
