# Glossaire

**ADR** — Architecture Decision Record. Décision d'architecture datée et
numérotée, consignée dans [Décisions](Decisions).

**Baseset** — Jeu de graphismes de base d'OpenTTD. Nous utilisons OpenGFX
(libre), jamais les assets originaux de Transport Tycoon.

**Chunk** — Bloc de terrain (ex. 32×32 tuiles) rendu par un maillage unique.

**DoCommand / CmdQueue** — API interne d'OpenTTD pour exécuter une action de jeu
(construction, achat…). Le pont l'utilise au lieu de manipuler l'état.

**Driver web** — Driver vidéo minimal ajouté à OpenTTD pour que la boucle ne
bloque pas et soit pilotée par `ottd_step()`.

**Emscripten / emsdk** — Chaîne de compilation C/C++ vers WebAssembly.

**Hash d'état** — Empreinte déterministe de la simulation, utilisée pour détecter
une désynchronisation.

**Headless** — Sans fenêtre, sans SDL, sans audio. Le moteur tourne uniquement
pour la simulation.

**Input delay (D)** — Nombre de ticks entre l'émission d'une commande et son
exécution, pour absorber la latence réseau.

**Lockstep** — Modèle où tous les pairs exécutent la même simulation avec les
mêmes commandes aux mêmes ticks.

**NewGRF** — Extension de contenu OpenTTD. Le support complet est hors périmètre
initial.

**NIP-78** — Type d'événement Nostr utilisé pour publier l'annuaire des parties.

**OpenGFX** — Baseset graphique libre (GPL-2.0) compatible OpenTTD.

**Pair (peer)** — Participant du réseau P2P ; l'hôte est un pair particulier.

**Resync** — Resynchronisation d'un pair désaccordé par rechargement d'une
sauvegarde de l'hôte.

**Snapshot** — Photographie structurée de l'état du jeu envoyée au frontend
(carte + entités + économie).

**Tick** — Pas de simulation. OpenTTD tourne à 30 ticks/s ; un jour de jeu dure
74 ticks.

**Tuile (tile)** — Case de la carte OpenTTD (16×16 px dans le jeu d'origine).

**Trystero** — Bibliothèque P2P (WebRTC) avec signalisation Nostr, utilisée pour
le transport.

**WASM** — WebAssembly, format binaire exécuté dans le navigateur.

**Worktree** — Copie de travail Git isolée partageant le même dépôt, utilisée
par chaque agent.
