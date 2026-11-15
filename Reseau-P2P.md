# Réseau P2P

## 1. Principes

- **Aucun serveur de jeu.** L'hôte est un pair comme les autres ; il séquence les
  ticks et relaie les commandes.
- **Aucun backend applicatif.** La signalisation WebRTC utilise des relais Nostr
  publics (gratuits, remplaçables). Un serveur TURN optionnel peut être
  configuré pour les NAT stricts.
- **Lockstep déterministe.** Chaque pair exécute le même moteur WASM et rejoue
  les mêmes commandes aux mêmes ticks. On ne transporte pas l'état, sauf en
  secours.
- **Confiance explicite.** Pas d'anti-triche : l'hôte est autoritaire sur le tick
  et sur l'attribution des commandes. On valide la forme, la taille et le débit,
  pas les intentions.

## 2. Composants

```
src/net/
  transport.ts   # Trystero / BroadcastChannel / mémoire
  types.ts       # messages versionnés + guards
  lobby.ts       # état du salon, hôte autoritaire
  directory.ts   # annuaire public Nostr
  session.ts     # lockstep, hash, reprise, migration
  constants.ts   # canaux, timeouts, limites
```

## 3. Transport

```ts
interface Transport {
  readonly selfId: string;
  peers(): string[];
  send(channel: string, data: unknown, target?: string | string[]): void;
  on(channel: string, fn: (data: unknown, peerId: string) => void): () => void;
  onPeerJoin(fn: (peerId: string) => void): () => void;
  onPeerLeave(fn: (peerId: string) => void): () => void;
  ping(peerId: string): Promise<number>;
  leave(): void;
}
```

Modes :

| Mode | Usage |
|---|---|
| `trystero` | production : WebRTC via relais Nostr |
| `local` | développement : `BroadcastChannel`, plusieurs onglets |
| `memory` | tests : bus en mémoire avec latence/pertes injectables |

Règles :

- canaux courts (≤ 16 caractères), messages JSON sérialisables ;
- taille maximale par message (256 Ko), découpage des sauvegardes ;
- rate limit par pair (ex. 200 messages/s) ;
- erreurs exposées via `onError`, jamais silencieuses ;
- `leave()` libère les DataChannels, les timers et les listeners.

Paramètres d'URL : `?net=local` force le transport local ; `?room=CODE&host=ID`
rejoint une partie par lien d'invitation.

## 4. Canaux et messages

| Canal | Direction | Contenu |
|---|---|---|
| `hello` | tous → tous | version protocole, joueur, nom, capacité |
| `lobby` | hôte → tous | état des slots, réglages |
| `cmd` | client → hôte | commande locale + séquence |
| `turn` | hôte → tous | `{ tick, commands[] }`, y compris vide |
| `hash` | tous → hôte | hash d'état au tick N |
| `ack` | client → hôte | dernier tick exécuté |
| `resync` | hôte → client | sauvegarde + tick de reprise |
| `chat` | tous → tous | message de salon |
| `leave` | pair → hôte | départ volontaire |
| `sys` | tous → tous | réservé au handshake Trystero (IDs logiques ↔ physiques) |

Tous les messages portent `v` (version) et sont validés par un guard avant
traitement. Un message inconnu ou trop gros est ignoré et journalisé.

## 5. Lobby

- L'hôte est autoritaire : slots (≤ 8), couleurs uniques, équipes, prêt, chat,
  démarrage.
- Un slot humain est prêt explicitement ; l'hôte est prêt implicitement.
- Démarrage si tous les humains sont prêts et qu'il y a ≥ 1 autre participant
  (IA incluse).
- Le lien d'invitation contient `room` et `host` pour éviter les collisions.
- Aucune migration d'hôte dans le lobby : si l'hôte part, le salon se ferme.

## 6. Annuaire public (Nostr)

Événement NIP-78 `kind 30078` :

```
tags:
  ['d', 'opentt3d:<roomId>']
  ['t', 'opentt3d-lobby-v1']
  ['expiration', now + 120]
content: JSON { roomId, name, host, players, max, status, version, created }
```

- Republication toutes les 20 s (heartbeat) et à chaque changement.
- `status: closed` au départ.
- Les abonnés filtrent `kinds:[30078], '#t':['opentt3d-lobby-v1'], since: now-120`,
  gardent l'événement le plus récent par `d` et ignorent les entrées expirées,
  fermées ou d'une autre version.
- Clés éphémères par session navigateur.
- Relais par défaut : `relay.damus.io`, `nos.lol`, `relay.primal.net`,
  `nostr.mom`, `relay.nostr.net` (modifiables dans les réglages).

## 7. Lockstep

### 7.1 Paramètres

| Paramètre | Valeur |
|---|---|
| Tick rate | 30 ticks/s |
| Input delay `D` | 2 à 6 ticks, adaptatif selon le RTT |
| Hash | toutes les 50 ticks |
| ACK | toutes les 10 ticks |
| Rattrapage | 4 ticks max par frame |
| Pause si retard | 50 ticks (5 s) |
| Historique des tours | 600 ticks |
| Chunk de sauvegarde | 32 Kio de caractères, 1 024 chunks max |

### 7.2 Algorithme

```
Hôte, tick courant T :
  - collecte les commandes reçues (locales + clients)
  - finalise le tour T+D (contigu, jamais deux fois)
  - trie par (joueur, séquence d'arrivée)
  - diffuse { tick: T+D, commands }
  - exécute les ticks disponibles

Client :
  - envoie ses commandes à l'hôte dès qu'elles sont émises
  - exécute le tick N seulement si le tour N est reçu
  - sinon attend (waitingFor)
  - rattrape si en retard
  - ACK périodiquement
```

Les tours vides sont envoyés (ou batchés) pour ne pas bloquer la simulation.

### 7.3 Démarrage

L'hôte ne démarre pas le tick 0 avant d'avoir reçu le `hello` de tous les pairs
attendus. Le tick 0 est diffusé avec les réglages de partie et le seed.

### 7.4 Hash et resynchronisation

- Chaque pair envoie `hash { tick, hash }` toutes les 50 ticks.
- Si l'hôte détecte un désaccord : il sérialise l'état à un tick frontière futur,
  l'envoie en morceaux, puis reprend les tours à partir de ce tick.
- Le client recharge la sauvegarde, exécute les tours suivants, reprend.
- Chaque resync incrémente `desyncs` et est journalisée.

### 7.5 Départ et migration d'hôte

- Départ volontaire : commande `leave` injectée par l'hôte ; le joueur devient
  spectateur.
- Perte de l'hôte : le pair humain au plus faible index devient hôte, collecte
  les derniers tours connus, et reprend la séquence. Les pairs en désaccord
  utilisent la sauvegarde la plus récente.
- Timeout sans nouvelle de l'hôte : 15 s → `lost: true`, retour au menu avec
  proposition de sauvegarde.

## 8. Rejoindre en cours de partie

1. Le nouveau pair envoie `hello`.
2. L'hôte vérifie version + protocole + place disponible.
3. Il sérialise l'état au tick N (compression), le découpe en chunks de 64 Ko.
4. Le client assemble, charge, confirme le hash de N.
5. L'hôte reprend les tours à N+1 avec le nouveau pair.

Refus explicite si version incompatible, place indisponible ou partie trop
avancée pour la taille de sauvegarde.

## 9. Robustesse réseau

- Détection de pairs silencieux (heartbeat + timeout).
- Pause explicite « En attente de … » plutôt que simulation divergente.
- Relais Nostr configurables ; TURN optionnel pour les NAT symétriques.
- Statistiques exposées au HUD : ping, retard de tour, resyncs, état des relais.
- Aucune reconnexion automatique silencieuse : l'utilisateur voit l'état.

## 10. Tests

- Transport mémoire : join/leave, ciblage, latence, pertes, rate limit.
- Session : 2 à 4 pairs, 2 000 ticks, hashes identiques.
- Désync forcée → resync en < 3 s.
- Départ d'un pair, migration d'hôte.
- Messages malformés, surdimensionnés, canaux inconnus.
- E2E Playwright : deux onglets en `?net=local`.

## 11. Limites assumées

- Pas d'anti-triche compétitif : l'hôte peut tricher.
- La qualité dépend des relais publics et du NAT.
- Le lockstep exige des builds strictement identiques : une version différente
  est refusée.
- Les sauvegardes volumineuses peuvent ralentir l'arrivée d'un joueur.
- L'implémentation de la vague 1 utilise un input delay fixe (défaut 3) ;
  l'adaptation automatique au RTT et l'arbitrage des partitions d'hôte restent
  à faire (#39).
- Trystero est validé par les types et les tests mémoire/local ; le test réel à
  deux navigateurs arrive avec #40.

## 12. Implémentation — vagues 1 et 2

### Session (PR #49)

- `src/net/session.ts` : `createNetSession`, `issue`, `update`, `alpha`,
  `stats`, `onDesync`, `requestResync`, `provideSave`, `sendChat`, `onChat`.
- Chunk de sauvegarde : 32 Kio de caractères, 1 024 chunks max (≈ 32 Mo).
- Historique de 600 tours ; rattrapage borné à 4 ticks/frame ; pause à 50 ticks
  de retard.
- Migration d'hôte de base : élection du pair humain au plus faible index,
  reprise du dernier tour connu, renvoi des commandes non confirmées.

### Lobby (PR #51)

- `src/net/lobby.ts` et `src/net/lobby-types.ts`.
- Canaux : `lobby` (état complet), `lobby-join`, `lobby-slot`, `lobby-chat`,
  `lobby-start`, `lobby-closed`, `lobby-kick`, `lobby-error`.
- Index joueur stable attribué une fois ; couleurs uniques ; noms et chat
  nettoyés et bornés ; hôte implicitement prêt ; démarrage si tous les humains
  sont prêts et ≥ 2 slots (IA incluse).
- L'hôte est la seule source d'état ; les clients envoient des intentions et
  n'acceptent les messages d'état que de l'hôte attendu.
- Pas de migration d'hôte dans le lobby : fermeture explicite et message clair.
- Invitation : `?room=CODE&host=ID` via `buildInviteLink` / `parseInviteLink`.

### Annuaire (PR #51)

- `src/net/directory.ts` : NIP-78 `kind 30078`, tags `d`, `t`, `expiration`.
- Heartbeat 20 s, TTL 120 s, republication sur changement, tombstone `closed`.
- Backend mémoire partageable et horloge injectée pour les tests ; `tick()`
  pilote heartbeat et expiration.
- `quickMatch` ignore les entrées fermées, pleines ou d'une autre version.
- Relais Nostr réels non testés en CI (backend mémoire) ; signatures via
  `SimplePool`.

### UI multijoueur (PR #74)

- Menu « Multijoueur », écrans créer/rejoindre/salon, annuaire public local,
  deep link `?room=CODE&host=ID`, `?net=local`.
- `src/ui/localDirectory.ts` : annuaire BroadcastChannel dédié au mode local
  (l'annuaire mémoire de `src/net` n'est pas partagé entre onglets).
- `src/ui/networkRunner.ts` : adaptateur `EngineDriver → Runner` et façade `Game`
  qui ne consomme que les ticks exécutés par `NetSession`.
- `GameSession` en réseau : même seed pour tous, ticks via `session.update`,
  alpha réseau, HUD « Hôte · tick · joueurs · resync », pause/vitesse
  verrouillées, porte de refus des retardataires, perte d'hôte explicite.
- Chat de salon fonctionnel ; chat de partie en toasts.
- Deux onglets `?net=local` validés (hashes identiques, `desyncs = 0` sur les
  passes propres) ; le throttling d'un onglet en arrière-plan peut provoquer des
  resyncs (#39/#40).

### Join en cours de partie (PR #88)

Canaux ajoutés (join protocol v1, compatible net v1) : `join-request`,
`join-accept`, `join-chunk`, `join-ready`, `join-reject`.

- Hôte : `admitPeer(peerId, player?)`, `closeJoinWindow`, `onJoin`.
- Client : `requestJoin(hostPeerId, player?)`, `joinPhase`, `joinProgress`,
  `onJoin`.
- À l'admission, l'hôte sérialise l'état au tick frontière N, capture le hash,
  envoie les chunks (32 Kio × 1 024), attend le `join-ready` avec hash identique,
  puis envoie les tours N+1. La sauvegarde couvre 0..N-1.
- Pause globale pendant le transfert (un seul à la fois), timeout configurable
  (`joinTimeoutMs`), refus `version|full|started|closed|invalid-save|timeout`.
- Options : `maxPlayers`, `engine`, `playerName`, `autoAdmit`.
- Tests : join au tick 500, deux joins successifs, version/partie pleine/
  fenêtre fermée, hash divergent, chunk corrompu, timeout ; `desyncs = 0`.

Limites : pas de compression, un transfert simultané, pas de rejoin après
`leave`, pas de connaissance des joueurs tardifs lors d'une migration d'hôte.

### UI de join tardif (PR #101)

- Hôte : panneau « Retardataires » dans la partie (ouvrir/fermer la fenêtre,
  autoriser/refuser, progression sérialisation/envoi, joueurs, lien).
- Client : probe `late-query`/`late-offer`, écran « Rejoindre la partie en
  cours », overlay `joinPhase`/`joinProgress`, chargement, hash, reprise.
- `GameSession` en mode *prepared join* : moteur/runner/session déjà chargés,
  pas de régénération du monde.
- Correctifs isolés : `Runner.saveNow`, `NetSession.pendingJoins`, directions
  mock après `load`, faux stall évité.
- Timeouts portés à 60 s hôte / 90 s client pour les grosses sauvegardes WASM.
- Test 3 pairs mock : join manuel, hashes identiques, `desyncs = 0`.
- Limites : transfert non compressé, rejoin après `leave` non géré, Trystero
  non exercé (E2E #40), entreprise partagée (#99).

### Lockstep avec le moteur WASM (PR #98)

- `WasmEngine.saveSync/loadSync` et `engineBuildId` ; Runner réseau synchrone
  (`serialize` base64, `load` vérifié, `synchronous = true`).
- `LobbySettings.engine = mock|wasm` et `StartInfo.engineBuild` ; l'hôte fige le
  moteur, les invités l'adoptent. Un mélange de modes ou un build incohérent est
  refusé avant d'allouer un moteur.
- Chaque pair crée le même monde (seed/config) et partage le moteur entre le
  Runner et la façade `Game` (pas de double simulation).
- Les commandes passent par `NetSession.issue`, sont appliquées sur chaque pair
  via `send` + `step(1)` ; hash toutes les 50 ticks, resync par sauvegarde.
- Test réel : 2 WasmEngine, 500 ticks avec IA, routes construites par les deux
  pairs, cartes identiques, `desyncs = 0` ; serialize/load et resync validés.
- Tailles > 512 ramenées à 512 pour rester identiques entre pairs.

Limites : `ENGINE_ARTIFACT_VERSION` est une constante frontend (pas un hash
binaire) ; les pairs partagent encore la même entreprise OpenTTD (#99) ;
latence 10 ticks/s + input delay ≈ 300 ms ; la sérialisation synchrone peut
figer une frame au resync.

### Limites

- Réseau mock uniquement ; le WASM réseau n'est pas encore branché.
- Join en cours de partie, transfert de sauvegarde et reconnexion manuelle :
  #38/#39.
- Les entrées `full`/`started` restent visibles jusqu'au TTL mais sont filtrées
  par `quickMatch`.
- Les relais Nostr publics peuvent être lents ou indisponibles : la liste est
  configurable et les erreurs sont exposées dans `diagnostics()`.
- L'annuaire Nostr réel n'est pas exercé en CI.
