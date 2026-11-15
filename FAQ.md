# FAQ

### Est-ce vraiment OpenTTD ?

Oui : le mode WASM exécute **OpenTTD 15.3 compilé en WebAssembly**, sans
réécriture de la simulation. Nous remplaçons le rendu, l'UI et le réseau.

### Pourquoi la démo par défaut utilise-t-elle un moteur « mock » ?

Le mock est léger, démarre instantanément, affiche des véhicules et permet de
tester le rendu, la construction et le réseau sans télécharger 16 Mo. Le moteur
réel est accessible avec `?engine=wasm` (ou depuis les réglages du salon).

### Faut-il un serveur ?

Non. Le jeu est statique (GitHub Pages), la simulation tourne dans le
navigateur, et le multijoueur est P2P via Trystero/WebRTC. Les relais Nostr ne
servent qu'à la signalisation.

### Où sont mes sauvegardes ?

Dans **IndexedDB**, sur votre navigateur. Rien n'est envoyé sur un serveur.
Vous pouvez exporter/importer un fichier `.ot3s` (WASM) ou `.json` (mock).

### Puis-je jouer hors ligne ?

L'app shell est mis en cache par la PWA. Le moteur WASM est mis en cache après
la première visite ; sans réseau, une partie déjà chargée peut continuer.

### Quels assets sont utilisés ?

OpenGFX 8.0 (GPL-2.0) pour les basesets. Aucun asset original de Transport
Tycoon Deluxe n'est distribué. Voir [Licence et crédits](Licence-et-credits).

### Pourquoi les IA construisent-elles seulement une ligne de bus ?

L'IA livrée est volontairement minimale et déterministe, pour peupler le monde
et tester le rendu/réseau. Une IA plus complète pourra être ajoutée sans changer
le moteur.

### Puis-je jouer sur mobile ?

Pas encore : l'interface et les contrôles sont pensés pour clavier/souris. Le
rendu WebGL peut fonctionner, mais l'expérience n'est pas optimisée.

### Le jeu est-il lent ?

Le rendu dépend du GPU et de la qualité. En qualité basse, une carte 128×128
tourne à 60 fps sur un laptop récent. Le moteur WASM coûte < 2 ms par snapshot ;
le goulot est le rendu et la sérialisation lors des joins/resync.

### Mes amis ne peuvent pas se connecter

Les relais Nostr publics peuvent être indisponibles, et certains NAT stricts
bloquent WebRTC. Essayez `?net=local` pour valider le jeu, changez de relais
dans les réglages, ou utilisez un TURN si vous en avez un. Voir
[Dépannage](Depannage).

### Où sont les ponts, tunnels, signaux avancés ?

Pas encore implémentés. Les routes, rails, gares, dépôts et signaux bloc le
sont. Voir [Jouer](Jouer) et [Roadmap](Roadmap).

### Le multijoueur attribue-t-il une entreprise par joueur ?

Pas encore : les pairs partagent l'entreprise locale. C'est la priorité #99
avant la release.
