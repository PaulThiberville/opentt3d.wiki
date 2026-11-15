# Décisions (ADR)

Journal des décisions d'architecture. Une décision est datée, numérotée et ne se
modifie pas : une nouvelle décision peut la remplacer (statut « remplacée par
ADR-XXXX »).

---

## ADR-0001 — TypeScript strict + Vitest + structure en couches

**Date** : 2026-11-15 · **Statut** : acceptée

### Contexte
Le projet doit être maintenu par plusieurs agents en parallèle et à long terme.
Fourmies utilise JavaScript + `node --test` ; OpenTT3D a un contrat de données
complexe (snapshots binaires, commandes) et une UI dense.

### Décision
- TypeScript strict (`noUncheckedIndexedAccess`, `verbatimModuleSyntax`).
- Vite 8 + Vitest 5.
- Couches : `engine` (contrat), `game` (orchestration), `render`, `ui`, `net`.
- Aucune dépendance de ces couches vers `main.ts` ; injection des dépendances.

### Conséquences
- Contrats vérifiés à la compilation, refactors plus sûrs.
- Coût d'entrée un peu plus élevé pour les agents ; compensé par le typage.
- Les tests réseau/moteur peuvent tourner sous Node sans DOM.

---

## ADR-0002 — OpenTTD épinglé + patches, pas de vendorisation

**Date** : 2026-11-15 · **Statut** : acceptée

### Contexte
OpenTTD est GPL-2.0, volumineux, et évolue. Nous devons pouvoir rebaser nos
modifications et distribuer les sources correspondantes.

### Décision
- Épingler un tag (15.3) + SHA256 dans `engine/upstream.lock`.
- Télécharger les sources à la demande (`engine/scripts/fetch.sh`), jamais les
  committer.
- Isoler nos modifications dans `engine/patches/` (petits) et `engine/bridge/`.
- Compiler via l'image Docker Emscripten officielle d'OpenTTD (emsdk 6.0.1).
- Ne pas committer les binaires WASM ; les produire en CI/release.

### Conséquences
- Dépôt léger, build reproductible.
- Mise à jour upstream = rebase de patches + tests de déterminisme.
- La distribution doit inclure les sources OpenTTD + patches (GPL).

### Alternatives rejetées
- Sous-module : alourdit le clone et complique les patches.
- Fork complet : divergence et maintenance ingérables.
- Vendoriser : dépôt énorme, revue impossible.

---

## ADR-0003 — Headless via build dédié + driver web non bloquant

**Date** : 2026-11-15 · **Statut** : acceptée

### Contexte
Le build Emscripten officiel produit une application SDL avec boucle bloquante.
Nous voulons piloter la simulation depuis JS, sans SDL, audio ni fenêtre.

### Décision
- Compiler avec `OPTION_DEDICATED=ON`.
- Ajouter un driver vidéo `web` minimal dont `MainLoop()` retourne immédiatement.
- Patcher `openttd_main` sous `__EMSCRIPTEN__` pour rendre la main sans
  `PostMainLoop()`.
- Exposer un pont C : boot, newgame, step, tick, hash, snapshot, save/load,
  commandes.

### Conséquences
- Contrôle total du rythme et du déterminisme.
- Quelques patches à maintenir à chaque montée de version.
- Pas de dépendance SDL/OpenGL côté moteur.

### Alternatives rejetées
- `emscripten_set_main_loop` : rythme imposé par le navigateur, difficile à
  verrouiller en lockstep.
- Réseau OpenTTD natif : incompatible WebRTC/TCP et inutile (lockstep applicatif).

---

## ADR-0004 — Snapshots 5 Hz + interpolation, rendu low-poly

**Date** : 2026-11-15 · **Statut** : acceptée

### Contexte
Le moteur tourne à 30 ticks/s, le rendu à 60 fps. Transférer l'état complet à
60 Hz est inutile et coûteux.

### Décision
- Snapshot complet au premier tick et à chaque changement de carte.
- Snapshots d'entités à 5 Hz ; interpolation des positions à 60 fps.
- Carte en tableaux typés ; delta de carte par la suite.
- Rendu low-poly stylisé, instancing, chunks de terrain.
- Moteur d'abord sur le thread principal, puis Web Worker.

### Conséquences
- Charge réseau et CPU réduite.
- Latence visuelle de 100–200 ms sur les changements d'état, acceptable pour un
  tycoon.
- Les événements ponctuels comblent les trous pour les effets (arrivées, etc.).

---

## ADR-0005 — Lockstep déterministe plutôt que snapshot autoritaire

**Date** : 2026-11-15 · **Statut** : acceptée

### Contexte
Deux modèles possibles : l'hôte simule et diffuse l'état, ou tous les pairs
simulent et n'échangent que les commandes.

### Décision
- **Lockstep déterministe** piloté par l'hôte : commandes horodatées, hash
  périodique, resynchronisation par sauvegarde.
- L'hôte est autoritaire sur le tick et l'attribution des commandes.
- Les sauvegardes ne servent qu'au démarrage, au join et à la reprise.

### Conséquences
- Bande passante minimale et confidentialité de l'état (chaque pair a son monde).
- Exige un moteur strictement déterministe et des builds identiques.
- Complexité : input delay, gestion des retards, resync.

### Alternatives rejetées
- Hôte autoritaire + snapshots : simple mais coûteux en bande passante et en
  CPU hôte, et contraire à l'esprit P2P.
- Rollback netcode : inadapté à un jeu à 30 ticks/s et à monde persistant.

---

## ADR-0006 — Licence GPL-2.0-or-later pour tout le dépôt

**Date** : 2026-11-15 · **Statut** : acceptée

### Contexte
Le projet compile et distribue OpenTTD (GPL-2.0) et des assets OpenGFX
(GPL-2.0). Une licence permissive sur le frontend créerait une ambiguïté.

### Décision
- L'ensemble du dépôt est sous GPL-2.0-or-later.
- Aucun asset Transport Tycoon original n'est distribué.
- Les crédits et sources sont fournis dans le wiki et dans les releases.

### Conséquences
- Conformité simple ; pas de double licence à gérer.
- Le projet reste open source et les contributions sont sous la même licence.

---

## ADR-0007 — Documentation exclusivement dans le wiki

**Date** : 2026-11-15 · **Statut** : acceptée

### Contexte
Le propriétaire du projet exige une documentation unique, à jour, sans dispersion
entre README, `docs/`, commentaires de PR et issues.

### Décision
- Le wiki GitHub est la seule documentation.
- Le dépôt ne contient qu'un README pointeur et des commentaires de code.
- Toute fonctionnalité terminée met à jour le wiki.
- Les issues servent au suivi, pas à la documentation durable.

### Conséquences
- Une seule source de vérité, facile à parcourir.
- Les agents doivent lire le wiki avant de coder.
- Les décisions sont consignées ici, pas dans les PR.

---

## ADR-0008 — Signalisation Nostr, aucun backend

**Date** : 2026-11-15 · **Statut** : acceptée

### Contexte
Le P2P WebRTC nécessite une signalisation. Héberger un serveur recréerait une
infrastructure à maintenir.

### Décision
- Signalisation via relais Nostr publics (Trystero).
- Annuaire des parties via des événements NIP-78 éphémères.
- Aucun compte, aucune donnée personnelle, aucun serveur applicatif.
- TURN optionnel configurable par l'utilisateur pour les NAT stricts.

### Conséquences
- Zéro infrastructure à maintenir.
- Dépendance à des relais publics (latence, disponibilité) : liste
  configurable et messages d'erreur clairs.
- Pas de matchmaking centralisé ni de classement global.
