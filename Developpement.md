# Développement

## 1. Prérequis

| Outil | Version |
|---|---|
| Node.js | 22 (voir `.nvmrc`) |
| npm | 10+ |
| Docker Desktop | optionnel : build moteur via image emsdk |
| emsdk 3.1.57 + CMake | fallback si Docker indisponible |

Le frontend se lance sans Docker. Le moteur nécessite Docker **ou** emsdk natif
3.1.57 + CMake (voir [Moteur WASM](Moteur-WASM#fallback-natif-sans-docker)).

## 2. Démarrage rapide

```bash
git clone https://github.com/PaulThiberville/opentt3d.git
cd opentt3d
npm install
npm run dev            # http://localhost:5173
```

Par défaut, le frontend utilise le **moteur mock**. Pour tester le moteur
OpenTTD réel en local :

```bash
npm run engine:fetch
npm run engine:build
npm run dev
# puis http://localhost:5173/?engine=wasm
```

Sur la démo Pages, `?engine=wasm` utilise les artefacts de la release
`engine-latest`.

## 3. Scripts

| Commande | Effet |
|---|---|
| `npm run dev` | serveur Vite |
| `npm run build` | typecheck + build production dans `dist/` |
| `npm run preview` | sert le build |
| `npm run typecheck` | TypeScript strict, sans émission |
| `npm test` | tests Vitest |
| `npm run test:watch` | tests en continu |
| `npm run lint` | ESLint sur tout le dépôt |
| `npm run format` | Prettier (écriture) |
| `npm run format:check` | vérification du formatage |
| `npm run engine:fetch` | télécharge OpenTTD 15.3 épinglé |
| `npm run engine:build` | compile le moteur WASM |
| `npm run engine:test` | smoke test Node du moteur |
| `npm run desktop` | build + lance l'app Electron sur `dist/` |
| `npm run desktop:dev` | Electron sur Vite (`npm run dev` à côté) |
| `npm run dist:mac` | DMG + ZIP macOS (arm64/x64) |
| `npm run dist:win` | installeur NSIS + ZIP Windows |
| `npm run dist:linux` | AppImage Linux |
| `npm run icon` | régénère `build/icon.png` depuis `build/icon.svg` |

## 4. Structure du dépôt

```
.github/workflows/   CI et Pages
engine/              sources OpenTTD, patches, pont C++, scripts
public/              assets statiques (WASM généré, gitignoré)
src/
  engine/            protocole + façade moteur + mock
  game/              boucle, état, sélection
  render/            Three.js
  net/               transport, lobby, lockstep
  ui/                HUD et écrans
tests/               tests Vitest (miroir de src/)
```

Toute la documentation est dans le wiki. **Ne créez pas de dossier `docs/` ni de
fichiers Markdown explicatifs dans le dépôt.**

## 5. Paramètres d'URL

| Paramètre | Effet |
|---|---|
| `?seed=1337` | graine du monde (défaut 1337) |
| `?size=256` | taille de carte : 128, 256 ou 512 |
| `?quality=low\|medium\|high` | force le preset de rendu |
| `?autostart=1` | démarre directement une partie (tests, démo) |
| `?engine=mock\|wasm` | choisit le moteur (mock par défaut ; `wasm` = OpenTTD réel) |
| `?net=local` | prévu pour le multi-onglets |
| `?room=CODE&host=ID` | lien d'invitation (lobby livré, UI à venir) |
| `?debug=1` | prévu : compteurs et overlays |

En local, `?engine=wasm` nécessite des artefacts dans `public/engine/`
(`npm run engine:build`). Sur Pages, ils sont téléchargés depuis la release
`engine-latest`. En développement, `window.__opentt3d` expose la session
courante, et les réglages sont persistés sous `opentt3d.settings.v1`.

### Sauvegardes locales

Les parties sont stockées dans **IndexedDB** (pas de backend) avec des slots,
un autosave glissant de 3 slots (5 min ou 9 000 ticks) et un export/import de
fichiers :

- moteur WASM : conteneur `.ot3s` (OpenTTD `.sav` + métadonnées) ;
- mock : `.json` déterministe.

Taille maximale 32 Mio par sauvegarde ; un `.sav` OpenTTD brut n'est pas accepté
directement. Les slots ne stockent que les métadonnées et les octets, jamais de
données personnelles.

## 6. Tests

- `npm test` : unitaires et intégration (Vitest).
- `npm run typecheck` : obligatoire avant PR.
- Tests moteur : `npm run engine:test` (nécessite le build WASM).
- E2E : Playwright (M5), solo et multi-onglets.
- Les tests réseau utilisent un transport mémoire et une horloge factice : ils
  ne dépendent ni du réseau ni d'un navigateur.

## 7. CI et déploiement

- **CI** (`.github/workflows/ci.yml`) : lint, format, typecheck, tests, build
  sur `develop` et sur chaque PR vers `main`/`develop`. Les pushes sur `main`
  ne relancent pas la CI : le workflow Pages effectue déjà tests + build.
- **Pages** (`.github/workflows/pages.yml`) : tests, build et déploiement à
  chaque push sur `main`. URL : <https://paulthiberville.github.io/opentt3d/>.
  Artefact conservé 1 jour.
- **Cache** (`.github/workflows/cache-cleanup.yml`) : purge horaire des caches
  GitHub Actions de plus d'une heure.
- Tous les jobs ont un timeout (5 à 20 min) pour éviter les runs fantômes.

### Artefacts lourds : manuels uniquement

Les artefacts lourds ne sont **jamais produits automatiquement** lors d'une
nouvelle version, d'un tag, d'une release ou d'un push :

- build moteur WASM : workflow `engine.yml`, `workflow_dispatch` seulement ;
- installeurs desktop : workflow `desktop.yml`, `workflow_dispatch` seulement ;
- publication des binaires : upload manuel dans la release `engine-latest` ou
  la release de version.

L'artefact Pages (`upload-pages-artifact`) est **uniquement** le bundle de
déploiement du site : il est conservé 1 jour et n'est pas un artefact de
release. Ne pas ajouter de déclencheur `push`, `tags` ou `release` aux
workflows `engine.yml` et `desktop.yml`.

### Politique de cache — 1 heure maximum

Pour préserver le quota Actions du propriétaire, **aucun cache ne doit vivre
plus d'une heure**. Cela s'applique aux caches npm, Docker/Buildx, Emscripten et
aux artefacts intermédiaires.

- Ne pas activer `cache-to: type=gha` sans clé horaire et sans purge.
- Les caches de build moteur doivent être clés par heure
  (`opentt3d-engine-${{ github.run_id }}` ou suffixe `YYYYMMDDHH`) pour expirent
  naturellement.
- Le workflow `cache-cleanup` supprime chaque heure les caches créés il y a plus
  de 60 minutes.
- Les artefacts de workflow (logs, binaires de release) ne sont pas des caches :
  ils suivent la rétention GitHub standard, à garder courte aussi.

Le build WASM sera ajouté comme job séparé (cache ≤ 1 h, artefact de release).
Une release se fait depuis `main` : bump de version, tag, notes, sources GPL.

## 8. Conventions de code

- TypeScript strict, `verbatimModuleSyntax`, `noUncheckedIndexedAccess`.
- Noms de code et API en anglais ; textes UI et documentation en français.
- Pas de `any` non justifié ; préférer `unknown` + guards.
- Modules courts, responsabilité unique, pas d'état global mutable.
- Trois espaces de noms : `EngineDriver` (moteur), `Game` (orchestration),
  `Renderer`/`UI` (présentation).
- Aucune dépendance nouvelle sans ADR ou validation du chef de projet.
- Commentaires utiles, pas de code commenté mort.

## 9. Branches et commits

- `main` : production, toujours déployable.
- `develop` : staging, intégration des PR.
- Branches de travail : `feat/<issue>-slug`, `fix/<issue>-slug`,
  `spike/<issue>-slug`.
- Commits conventionnels : `feat(engine): …`, `fix(render): …`,
  `test(net): …`, `chore(ci): …`.
- Une PR = une issue = un périmètre. Les PR des agents ciblent `develop`.

Voir [Agents](Agents) pour le workflow des sous-agents.

### Desktop Electron (optionnel)

L'app desktop est le même build Vite, servi depuis `dist/` par le schéma
privilégié `app://opentt3d/` (pas `file://`). Le renderer est sandboxé
(`contextIsolation`, `nodeIntegration: false`, CSP stricte avec
`'wasm-unsafe-eval'`), les liens externes partent dans le navigateur système et
seules les permissions clipboard/fullscreen/pointerLock sont accordées.
`electron/preload.cjs` n'expose que `window.opentt3dDesktop` (lecture seule).

En production, le moteur WASM est utilisé automatiquement si
`dist/engine/opentt3d-engine.js` est présent ; sinon le mock reste le défaut.
`--engine=mock|wasm` force un mode. En dev : `npm run dev` puis
`npm run desktop:dev` dans un second terminal.

Le workflow `.github/workflows/desktop.yml` est manuel, construit sur
`macos-15` et `windows-latest`, conserve les artefacts 1 jour et n'utilise
aucun cache. Il télécharge `engine-latest` et échoue si le WASM manque. Les
builds ne sont pas signés (voir [Release](Release)).

## 10. Dépannage| Symptôme | Piste |
|---|---|
| `docker: Cannot connect to the Docker daemon` | démarrer Docker Desktop (`open -a Docker`) |
| Build WASM très long | premier build à froid ; activer le cache Docker |
| `WebGL not supported` | activer l'accélération matérielle ou tester un autre navigateur |
| WASM refusé (MIME) | servir avec `Content-Type: application/wasm` (Vite le fait) |
| Écran noir | vérifier `?debug=1`, la console, la version du protocole |
| Tests réseau instables | utiliser le transport mémoire, pas `local` |
| `Out of memory` WASM | réduire la carte, augmenter la mémoire initiale, fermer des onglets |

## 11. Licence et conformité

Le dépôt est GPL-2.0-or-later. Toute distribution du moteur compilé doit inclure
les sources correspondantes (OpenTTD + patches + pont). Ne jamais ajouter
d'assets Transport Tycoon originaux. Voir
[Licence et crédits](Licence-et-credits).
