# Dépannage

## Le jeu affiche un écran noir / WebGL indisponible

- Vérifiez que l'accélération matérielle est activée dans le navigateur.
- Essayez Chrome/Edge récent, puis Firefox.
- Mettez à jour les pilotes graphiques.
- Réduisez la qualité via `?quality=low`.

## Le moteur WASM ne charge pas (404)

Le mode `?engine=wasm` a besoin des artefacts `engine/opentt3d-engine.js`,
`.wasm` et `.data`.

- Sur la démo Pages, ils viennent de la release `engine-latest` ; vérifiez que
  le déploiement a bien récupéré la release.
- En local : `npm run engine:fetch && npm run engine:build`.
- Vérifiez que `public/engine/` contient les trois fichiers.
- Le message d'erreur du jeu indique l'URL manquante.

## « Build moteur incompatible » en multijoueur

Les deux pairs doivent utiliser exactement le même build WASM. Rechargez la
page pour récupérer la dernière version, ou utilisez le mock pour tester.

## Le join tardif échoue

- L'hôte doit avoir ouvert une fenêtre de join (« Retardataires »).
- La partie peut être pleine ou la version incompatible.
- Les grosses sauvegardes WASM peuvent dépasser le timeout sur un réseau lent ;
  réessayez ou utilisez une carte plus petite.
- En onglet d'arrière-plan, le navigateur peut throttler le jeu : revenez sur
  l'onglet et attendez la resynchronisation.

## La sauvegarde échoue

- Quota IndexedDB dépassé : supprimez d'anciens slots ou exportez-les.
- Taille maximale : 32 Mio par sauvegarde.
- Un `.sav` OpenTTD brut n'est pas accepté ; utilisez le conteneur `.ot3s`
  exporté par le jeu.

## Le jeu est lent

- Passez en qualité basse.
- Réduisez la carte (128×128).
- Fermez les autres onglets gourmands.
- Le rendu en SwiftShader (headless/VM) est très lent : ce n'est pas
  représentatif d'un GPU.

## Le multijoueur local ne trouve pas le salon

- Vérifiez que les deux onglets utilisent `?net=local`.
- Le lien d'invitation doit contenir `room` et `host`.
- Le nom du salon et la version doivent être identiques.
- En cas de doute, rechargez les deux onglets.

## Les relais Nostr sont injoignables

- Les relais publics sont parfois instables ; la liste est configurable dans
  les réglages.
- Derrière un NAT strict, WebRTC peut échouer sans TURN.
- Le mode `?net=local` permet de vérifier que le jeu fonctionne sans réseau.

## Une nouvelle version ne s'affiche pas

La PWA met l'app shell en cache. Utilisez le bouton de mise à jour proposé, ou
forcez le rechargement (Ctrl+Shift+R). Les anciens caches sont nettoyés à
l'activation du nouveau service worker.

## Signaler un bug

Ouvrez une issue avec : navigateur/OS, mode (mock/WASM), taille de carte,
URL (sans données personnelles), étapes, capture et messages console.
