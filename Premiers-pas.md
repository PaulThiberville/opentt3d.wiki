# Premiers pas

## Jouer tout de suite

| Mode | Lien | Description |
|---|---|---|
| Démo | <https://paulthiberville.github.io/opentt3d/> | Moteur mock, véhicules et construction, idéal pour découvrir le rendu |
| OpenTTD réel | <https://paulthiberville.github.io/opentt3d/?engine=wasm&autostart=1&size=128&quality=low> | Moteur OpenTTD 15.3 compilé en WebAssembly |

Le mode **mock** est une simulation locale simplifiée mais déterministe : elle
sert de démonstration et de terrain de test pour le rendu, l'UI et le réseau.
Le mode **WASM** exécute le vrai moteur OpenTTD, avec sa carte, ses villes, ses
industries et ses entreprises IA.

## Configuration conseillée

- Navigateur récent : Chrome, Edge, Firefox ou Safari (WebGL2 recommandé).
- Clavier + souris ; le jeu n'est pas encore optimisé pour le tactile.
- Écran 1280×720 minimum.
- Le premier chargement du moteur réel télécharge ~16 Mo (JS + WASM + données
  OpenGFX) ; les visites suivantes sont plus rapides.

## Lancer une partie

1. Ouvrir la démo.
2. Cliquer sur **Nouvelle partie**.
3. Choisir la graine, la taille (128/256/512), la qualité et le moteur
   (mock par défaut, ou `?engine=wasm` dans l'URL).
4. Attendre la génération, puis jouer.

## Commandes essentielles

| Action | Commande |
|---|---|
| Orbite | clic droit ou Alt + glisser |
| Déplacer la caméra | clic gauche/milieu, flèches ou WASD |
| Zoom | molette (vers le curseur) |
| Sélectionner | clic gauche |
| Suivre un véhicule | double-clic |
| Pause | Espace ou bouton |
| Quitter un outil / fermer | Échap |
| Sauvegarder | menu pause → Sauvegarder |

## Ensuite

- [Jouer](Jouer) — construction, véhicules, économie, sauvegardes.
- [Multijoueur](Multijoueur) — salon local et join tardif.
- [FAQ](FAQ) — questions fréquentes.
- [Dépannage](Depannage) — WebGL, WASM, réseau.
