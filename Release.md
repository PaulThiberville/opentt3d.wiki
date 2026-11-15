# Release

## Définition d'une version livrable

Une version est livrable quand :

1. le jeu solo est jouable de bout en bout (mock et WASM) ;
2. le multijoueur P2P fonctionne à 2–3 pairs, avec join tardif ;
3. les sauvegardes locales et l'export/import fonctionnent ;
4. les parcours critiques sont couverts par des tests (unitaires, intégration, E2E) ;
5. l'app est déployée sur Pages, installable en PWA, et documentée dans le wiki ;
6. les limites connues sont écrites noir sur blanc.

« Jeu entier » signifie **tous les jalons M0 → M5 du périmètre OpenTT3D**, pas une
parité exhaustive avec toutes les fonctionnalités d'OpenTTD (NewGRF avancés,
signaux complexes, tous les types d'industries, etc.).

## Périmètre v1.0

### Inclus

- Moteur OpenTTD 15.3 WASM headless, déterministe.
- Rendu 3D : terrain, eau, villes, industries, végétation, véhicules, jour/nuit.
- Assets 3D procéduraux Three.js : véhicules, bâtiments, gares/dépôts, industries.
- Construction : routes, rails, gares, dépôts, signaux bloc.
- Véhicules : achat/vente, tournées, démarrage, revenus (mock) et commandes réelles.
- IA minimale, options de partie (climat, année, difficulté, IA, tailles).
- HUD, minimap, news, sélection, menus, réglages.
- Sauvegardes locales IndexedDB, autosave, export/import `.ot3s`/`.json`.
- Multijoueur P2P : lobby, invitations, lockstep mock/WASM, join tardif, resync.
- Une entreprise par joueur (si #99 livré).
- PWA installable, app shell hors ligne.
- Tests E2E navigateur.
- Documentation utilisateur et technique dans le wiki.

### Hors périmètre v1.0 (documenté)

- Ponts, tunnels, signaux avancés, électrification.
- Refit cargo, ordres conditionnels/plein chargement/transfert.
- NewGRF, mods, éditeur de scénarios.
- Audio avancé (Doppler, occlusion, musique adaptative riche).
- i18n complète FR/EN (si #44 non livré).
- Desktop Electron (si #43 non livré).
- Anti-triche, matchmaking centralisé, classements.
- Mobile/tactile.
- Parité graphique avec OpenTTD (assets 2D, tous les modèles).

## Checklist de release

### Code et qualité

- [ ] `npm ci`
- [ ] `npm run lint`
- [ ] `npm run format:check`
- [ ] `npm run typecheck`
- [ ] `npm test` (avec artefacts WASM)
- [ ] `npm run build`
- [ ] `npm run e2e` (solo + réseau local + WASM)
- [ ] Aucun secret, binaire WASM ou asset propriétaire committé.

### Fonctionnel

- [ ] Démo mock : nouvelle partie, construction, véhicules, sauvegarde.
- [ ] WASM : chargement, carte réelle, construction, IA, sauvegarde/reprise.
- [ ] Multijoueur : 2 onglets, 3e join tardif, hashes identiques.
- [ ] PWA : installation, hors ligne app shell, mise à jour.
- [ ] Pages : déploiement vert, assets `engine-latest` servis.

### Documentation

- [ ] README pointeur à jour.
- [ ] Wiki : Premiers pas, Jouer, Multijoueur, FAQ, Dépannage, Architecture,
      Moteur, Réseau, Roadmap, Decisions, Release.
- [ ] Crédits et licence GPL-2.0 à jour.
- [ ] Notes de version avec limites connues.

## Procédure de publication

> **Aucun artefact lourd n'est généré automatiquement par la release.** Les
> workflows moteur et desktop sont manuels (`workflow_dispatch`) et les binaires
> sont joints à la release après vérification. Ne jamais ajouter de déclencheur
> `push`, `tags` ou `release` à ces workflows.

1. Mettre à jour la version dans `package.json` (ex. `1.0.0`).
2. Mettre à jour [Journal](Journal) et cette page.
3. PR `develop` → `main`, CI verte, merge.
4. Vérifier le déploiement Pages et `?engine=wasm`.
5. Créer le tag `v1.0.0` et la release GitHub :
   - notes (fonctionnalités, limites, crédits) ;
   - lien vers la démo ;
   - sources GPL et procédure de build.
6. Vérifier les artefacts `engine-latest` et les checksums.
7. Publier l'annonce (README/wiki).

### Artefacts desktop

1. Lancer manuellement le workflow « Desktop builds ».
2. Télécharger les artefacts `opentt3d-macos` et `opentt3d-windows`.
3. Vérifier le DMG, le ZIP, l'installeur NSIS et le ZIP Windows.
4. Joindre ces fichiers à la release GitHub (le workflow ne publie pas).

Les builds macOS sont signés ad hoc (lancement possible sur Apple Silicon) mais
non notariés ; Gatekeeper exige un clic droit → Ouvrir. L'installeur Windows
n'est pas signé : SmartScreen peut afficher un avertissement.

## Matrice de validation navigateur

| Navigateur | Mock | WASM | Réseau local | PWA |
|---|---|---|---|---|
| Chrome desktop | requis | requis | requis | requis |
| Edge desktop | requis | requis | — | — |
| Firefox desktop | requis | requis | — | — |
| Safari desktop | best effort | best effort | — | — |
| Mobile | non supporté | non supporté | — | — |

Les performances GPU réelles doivent être mesurées sur au moins une machine
matérielle (hors SwiftShader) avant la v1.0.

## Risques de release

- Build WASM non automatisé en CI (workflow manuel) : vérifier les artefacts
  avant publication.
- `ENGINE_ARTIFACT_VERSION` manuel : incrémenter à chaque changement
  incompatible.
- Throttling des onglets en arrière-plan : resync attendu, à documenter.
- Taille du bundle (~1,1 Mo) et du WASM (~10 Mo) : première visite lente.
- Relais Nostr publics : disponibilité variable.
