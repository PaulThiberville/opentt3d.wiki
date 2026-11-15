# Multijoueur

## Principe

Le multijoueur est **pair-à-pair** : aucun serveur de jeu. L'hôte est un pair
comme les autres ; la signalisation WebRTC utilise des relais Nostr publics.
Chaque pair exécute la simulation en lockstep et n'échange que les commandes,
les hashes et les sauvegardes de secours.

## Tester en local

Le mode `?net=local` utilise `BroadcastChannel` : plusieurs onglets du même
navigateur peuvent jouer ensemble, sans réseau ni relais.

1. Onglet A : ouvrir <https://paulthiberville.github.io/opentt3d/?net=local>.
2. **Multijoueur → Créer un salon**.
3. Copier le **lien d'invitation**.
4. Onglet B : ouvrir le lien.
5. Dans le salon : se déclarer prêt, puis l'hôte démarre.
6. Pour rejoindre **après** le démarrage : l'hôte ouvre le panneau
   **Retardataires** et autorise le joueur ; le client voit la progression du
   transfert de sauvegarde.

## Moteur

- **Mock** : démonstration, léger, véhicules et construction.
- **WASM** : vrai moteur OpenTTD ; les deux pairs doivent utiliser le même
  build. L'hôte fige le moteur dans les réglages du salon, un build différent
  est refusé.

## Déroulement d'une partie

- L'hôte est autoritaire sur l'ordre des ticks et l'attribution des commandes.
- Input delay de quelques ticks, hash toutes les 50 ticks.
- En cas de désaccord, l'hôte envoie une sauvegarde et le pair resynchronise.
- Si l'hôte quitte, le pair humain au plus faible index peut reprendre.
- Un pair qui rejoint en cours reçoit la sauvegarde au tick frontière N, vérifie
  le hash, puis reprend les tours N+1. La simulation est mise en pause pendant
  le transfert.

## Limites

- Les joueurs partagent encore la même entreprise OpenTTD ; l'attribution d'une
  entreprise par joueur est en cours (#99).
- Transfert de sauvegarde non compressé ; un seul join à la fois.
- Pas de rejoin après un départ volontaire.
- En `?net=local`, le throttling d'un onglet en arrière-plan peut provoquer un
  resync au retour (comportement normal du lockstep).
- Trystero/WebRTC n'est pas encore validé par un test E2E automatisé (#40).
- Pas d'anti-triche : l'hôte peut tricher.

## Vie privée

- Pas de compte, pas de télémétrie, pas de cookies publicitaires.
- Les relais Nostr ne voient que les métadonnées du salon (nom, code,
  joueurs, statut).
- Les sauvegardes restent locales (IndexedDB) et ne sont transférées qu'aux
  pairs de la partie.
