# Protocole moteur ↔ frontend

Source de vérité : [`src/engine/protocol.ts`](https://github.com/PaulThiberville/opentt3d/blob/develop/src/engine/protocol.ts).

Version courante : **1**. Toute modification incompatible incrémente
`PROTOCOL_VERSION` et doit être documentée ici avant merge.

## 1. Unités et repères

- 1 tuile = 16 px OpenTTD.
- Positions en **tuiles** (fractionnaires pour l'interpolation).
- X vers l'est, Y vers le sud, Z vers le haut.
- Direction OpenTTD 0..255 (0 = est, 64 = sud, 128 = ouest, 192 = nord).
- Hauteurs en demi-niveaux OpenTTD (0..15).
- Dates : année, mois, jour, fraction de jour 0..73.

## 2. `WorldSnapshot`

```ts
interface WorldSnapshot {
  meta: { protocol, tick, hash, sequence };
  economy: { year, month, day, dayFraction, speed, paused };
  map: MapSnapshot | null;     // null = inchangée depuis le dernier snapshot
  companies: CompanySnapshot[];
  towns: TownSnapshot[];
  industries: IndustrySnapshot[];
  stations: StationSnapshot[];
  depots: DepotSnapshot[];
  vehicles: VehicleSnapshot[];
  news: NewsItem[];
  events: WorldEvent[];
}
```

### 2.1 Carte

`MapSnapshot` contient six tableaux de `width * height` octets, indexés
`y * width + x` :

| Champ | Contenu |
|---|---|
| `kind` | `TILE_KIND_INDEX` (void, clear, grass, water, rail, road, house…) |
| `heightMap` | hauteur 0..15 |
| `owner` | entreprise ou `COMPANY_NONE` (255) |
| `slope` | pente OpenTTD brute |
| `flags` | eau, neige, désert, pont, tunnel, signal, électrifié |
| `trackBits` | bits de voie bruts pour le rendu des rails/routes |

Règles :

- La carte complète est envoyée au premier snapshot et à chaque changement.
- Les snapshots suivants peuvent avoir `map: null`.
- Le frontend conserve la dernière carte et la remplace atomiquement.
- Les tableaux sont copiés ou transférés ; aucune vue sur le heap WASM ne doit
  survivre à un `step()` (la mémoire peut croître).

### 2.1.1 Transport binaire (WASM)

Le pont n'envoie pas les tableaux en JSON. `ottd_snapshot_map` expose un buffer
binaire versionné (en-tête 64 o, répertoire de 6 couches, données contiguës) que
le loader TypeScript recopie dans six `Uint8Array`. Le JSON contient un
descripteur `map` (dimensions, encodage, taille) et les entités.

Contraintes :

- appeler `ottd_snapshot_map` et `ottd_snapshot_json` **dos à dos**, sans
  `step()`, et vérifier `map.tick === meta.tick` ;
- ne jamais conserver une vue sur le heap WASM au-delà du snapshot ;
- `sequence` JSON et `sequence` carte sont indépendants ;
- le mode delta (à venir, #69) utilisera `flags` bit 0 = 0 et un rectangle sale,
  avec fallback complet.

### 2.2 Entités

- **Véhicule** : id, type (`train|road|ship|aircraft`), entreprise, position
  fractionnaire en tuiles, direction 0..255, vitesse en tuiles/jour, statut,
  cargaison, cibles d'ordres, profit, âge. `orderKinds` optionnel lève
  l'ambiguïté entre ids de gares et de dépôts ; sans lui, l'UI applique
  l'inférence historique (gares d'abord).
- **Gare** : id, entreprise, nom, type (`train|road|ship|airport`), centre,
  emprise, attente par cargo.
- **Dépôt** : id de pool stable, entreprise, `kind: road|rail`, tuile entière
  `x`/`y`, direction 0..3, emprise 1×1 (champs `width`/`height` pour évolution).
  Les dépôts maritimes et hangars ne sont pas exposés en v1.
- **Ville** : id, nom, position, population, croissance, bâtiments, réputation
  (0..1000).
- **Industrie** : id, nom, type lisible, position, emprise `width`/`height`,
  production, transporté, stocks.
- **Entreprise** : id, nom, président, couleur, trésorerie, prêt, valeur,
  revenus, dépenses, compteurs, IA, locale, faillite. Montants en livres non
  corrigées de l'inflation.
- **News** : tick, gravité, texte.
- **Événements** : arrivées/départs, faillite, croissance, production. Ils sont
  idempotents et horodatés.

### 2.3 Séquence et delta

`sequence` est strictement croissant. Un client qui reçoit une séquence
inférieure ou égale ignore le snapshot. Un trou de séquence force un snapshot
complet (le moteur le fournit à la demande).

## 3. `EngineCommand`

Toutes les commandes sont **déterministes** et rejouables.

```ts
type EngineCommand =
  | { type: 'pause'; paused: boolean }
  | { type: 'speed'; speed: 0 | 1 | 2 }
  | { type: 'console'; command: string }        // debug / scénarios
  | { type: 'build'; tool; company; from; to?; options? }
  | { type: 'vehicle'; action; company; vehicle?; depot?; model?; orders? };
```

### 3.1 Construction

`tool` : `road | rail | station | depot | signal | bridge | tunnel | clear`.

`options` porte les paramètres spécifiques : orientation, type de gare, longueur,
électrification, etc. Pour les segments `road`/`rail` :
`options.axis = 'x' | 'y'` indique le premier segment du tracé en L ; `to` est
omis pour une tuile isolée. Les coordonnées sont des tuiles entières.

Tant que #11 n'expose pas de `CommandResult` structuré, l'aperçu et les coûts
sont ceux des règles partagées du mock ; le moteur réel peut refuser un tracé
jugé valide par l'aperçu (pente, croisement, terrassement) et l'erreur est
affichée sans être contournée.

Depuis #11, le pont expose `ottd_command_result()` : le loader transforme le
résultat en news `info`/`error` dans le snapshot suivant, et l'UI affiche le
message du moteur. L'aperçu reste une estimation (règles du mock) ; seule la
réponse du moteur fait foi.

### 3.2 Véhicules

`action` : `buy | sell | refit | order | start | stop`. Les ordres référencent
des identifiants de gares/industries/dépôts, jamais des coordonnées libres, pour
rester stables.

`vehicle.buy` accepte `depotId` (prioritaire) ou `depot {x, y}` pour
compatibilité. `vehicle.order {kind:'depot', target:id}` valide l'id, le
propriétaire et le type de véhicule. Erreurs : `UNKNOWN_DEPOT`, `WRONG_OWNER`,
`WRONG_DEPOT_TYPE`, sans modification d'état.

### 3.3 Cycle de vie et sélection du moteur

Extensions ajoutées par le loader WASM (#13), compatibles avec le mock :

```ts
EngineInitOptions = {
  moduleUrl: string;
  memoryMiB?: number;
  debug?: boolean;
  onProgress?: (progress: number, message: string) => void;
  onWarning?: (message: string) => void;
};
EngineStatus = {
  ready, loading, progress, tick, paused, speed, lastError,
  warnings?: string[];   // options de partie non appliquées, artefacts, etc.
};
```

- `?engine=mock|wasm` choisit le pilote (mock par défaut).
- Tailles valides : **128, 256, 512** (le pont exige une puissance de 2).
- Le moteur réel avertit si climat/année/IA/difficulté sont demandés : le pont
  ne les applique pas encore (#60).
- `save`/`load` de `EngineDriver` ne sont pas encore branchés sur l'API C
  `ottd_save_size`/`ottd_save`/`ottd_load` (#61).

### 3.4 Sauvegarde mémoire (#61)

Le pont expose une sauvegarde binaire complète, indépendante du snapshot :

```c
int ottd_save_size(void);
int ottd_save(uint8_t* out, int capacity);
int ottd_load(const uint8_t* data, int len);
```

`ottd_save` renvoie le nombre d'octets écrits, ou la taille requise si `out`
est `NULL`/trop petit. Un conteneur commence par un en-tête `OT3S` de 32 octets
(magie, version 1, tailles, tick, FNV-1a 64), suivi des métadonnées du pont
(configuration de partie, avertissements) puis d'un `.sav` OpenTTD standard.
Le détail du layout et les codes d'erreur (`0`, `-1`..`-7`) sont dans
[Moteur WASM > Sauvegarde / chargement mémoire](Moteur-WASM#sauvegarde--chargement-mémoire-61).

Après un `ottd_load` réussi, le tick, le hash, la carte et les entités sont
identiques à l'instance source, mais les séquences `meta.sequence` repartent à
zéro : le premier snapshot reçu est complet. Le client doit donc remplacer son
état atomiquement, exactement comme après un snapshot initial.

Le frontend n'expose pas encore `EngineDriver.save/load` : le contrat TypeScript
n'utilise pas ces fonctions tant que `WasmEngine` ne les branche pas (#61).
Une sauvegarde corrompue ou tronquée est refusée sans modification de l'état ;
le module reste utilisable.

## 4. Erreurs

Les commandes renvoient un résultat :

```ts
interface CommandResult {
  ok: boolean;
  code?: string;        // ex. 'NOT_ENOUGH_MONEY', 'SLOPE_TOO_STEEP'
  message?: string;     // message français prêt pour l'UI
}
```

L'UI ne devine pas les règles : elle affiche le message du moteur.

## 5. Compatibilité

- Le frontend refuse un module dont `protocol` ne correspond pas à sa version.
- Une version mineure peut ajouter des champs optionnels ; le frontend ignore
  les champs inconnus.
- Une version majeure exige un nouveau build WASM et une nouvelle sauvegarde.
- Le hash d'état n'est comparable qu'entre builds identiques (même version de
  moteur, même protocole).

## 6. Snapshot de test

Un fichier de test (`tests/protocol.test.ts`) construit une petite carte avec
deux entreprises, une ville, une industrie, une gare et trois véhicules. Il sert
au frontend et aux tests réseau sans WASM. `MockEngine` fournit le même contrat
avec un monde animé déterministe.

## 7. Évolutions prévues

- v1.1 : sorties structurées de commandes, delta de carte par rectangles sales.
- v1.2 : signaux et états détaillés des ponts/tunnels.
- v2 : snapshot binaire compact (CBOR) pour les cartes 512×512 et plus.
