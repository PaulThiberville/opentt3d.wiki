# Audio

## 1. Objectif

Donner des retours d'interface et une ambiance au jeu **sans aucun fichier
audio**. Tout est synthétisé à la volée avec WebAudio : oscillateurs, bruit
filtré, enveloppes courtes. Aucun asset propriétaire, aucun téléchargement.

Le moteur audio est un service de présentation : il n'entre jamais dans la
simulation et n'influence pas le déterminisme du lockstep.

## 2. Architecture

```
src/audio/
  AudioEngine.ts    # contexte, bus master/effets/musique/ambiance, unlock, mute
  recipes.ts        # recettes procédurales (clics, construction, véhicules…)
  mapping.ts        # règles pures événement → son, distance/pan, eau, heure
  director.ts       # commandes / notifications / passages → AudioEngine
  sessionAudio.ts   # branchement d'une partie (Game) sur le moteur
  preferences.ts    # mute persistant (opentt3d.audio.v1)
  ui.ts             # gestes, clics/survols DOM, visibilité, focus
  context.ts        # interfaces WebAudio minimales + contexte par défaut
  throttle.ts       # anti-rafale par son
  soundIds.ts       # catalogue stable
```

`main.ts` crée **un seul** `AudioEngine` par page et l'installe au premier
geste. `GameSession` l'utilise via `SessionAudio` ; revenir au menu libère la
session mais garde le moteur pour les clics de menu.

## 3. Bus et réglages

- `master` : volume général (`masterVolume`).
- `sfx` : effets (`effectsVolume`) + ambiance.
- `music` : musique d'ambiance, atténuée à `MUSIC_LEVEL = 0.035`.
- `ambience` : vent, eau, oiseaux/grillons, sous `sfx`.

Les volumes sont lus depuis `opentt3d.settings.v1` et appliqués immédiatement
quand l'écran de réglages change. Le mute est persisté à part dans
`opentt3d.audio.v1` (`{ "muted": true }`) pour rester indépendant des autres
vagues UI.

## 4. Catalogue

| Famille | Sons |
|---|---|
| Interface | clic, survol, notification, erreur |
| Construction | route, rail, gare, dépôt, démolition |
| Véhicules | achat, démarrage, arrêt, vente |
| Économie | entrée d'argent, dépense |
| Alertes | avertissement, fin de partie |
| Passages | train proche, bus/camion proche |

Règles :

- une commande locale (`Game.events.command`) déclenche le son de l'outil ou de
  l'action ;
- une notification n'est sonore que si elle est utile : erreur, avertissement,
  nouvelle d'entreprise, revenu/dépense. Les messages informatifs de démarrage
  restent muets ;
- chaque son possède une fenêtre anti-rafale (`throttle.ts`) ;
- en pause/menu, seuls les sons d'interface restent audibles ; l'ambiance et la
  musique sont coupées ;
- en réseau, seules les commandes **locales** et les notifications pertinentes
  sont jouées : aucun bruit de construction distant.

## 5. Ambiance

- Vent : boucle de bruit brun filtré, présent en permanence, un peu plus fort la
  nuit.
- Eau : boucle de bruit passe-bande dont le gain suit la part d'eau dans un
  disque autour du point visé par la caméra.
- Oiseaux le jour, grillons la nuit, avec un rythme aléatoire doux.
- Densité et richesse selon la qualité : `low` = vent + eau, `medium` = animaux
  espacés, `high` = animaux plus présents.
- Musique : nappe très discrète (trois sinusoïdes filtrées), uniquement pendant
  une partie, jamais en pause/menu.

## 6. Spatialisation

À chaque snapshot, `AudioDirector` repère les véhicules en mouvement proches du
point visé par la caméra (≤ 16 tuiles). Le gain décroît quadratiquement avec la
distance et le panoramique suit la base caméra (`panBasis`). Un même véhicule ne
rejoue pas avant 9 s ; au plus un passage par snapshot.

## 7. Cycle de vie

- `unlock()` : création du contexte et des boucles au premier `pointerdown`,
  `keydown` ou `touchstart`.
- `setTabHidden(true)` : master à 0 et `AudioContext.suspend()`.
- `setFocused(false)` : master à 0 (fenêtre sans focus).
- `dispose()` : arrêt des boucles, déconnexion et fermeture du contexte.
- La session est détachée proprement au retour menu ; le moteur partagé reste
  disponible pour les clics.

## 8. Vérification manuelle

1. Charger le jeu sans geste (autostart) : aucun contexte audio n'est créé.
2. Cliquer un bouton du HUD : l'état debug `__opentt3d.audio.isUnlocked` passe à
   `true`.
3. Cliquer **🔊** : l'icône devient **🔇**, `opentt3d.audio.v1` contient
   `{"muted":true}` ; recharger la page conserve le mute.
4. Recliquer : le son revient et la préférence est mise à jour.
5. Construire une route puis un rail : deux timbres distincts.
6. Acheter un véhicule dans un dépôt : son d'achat ; le passage d'un train/bus
   proche est audible avec un pan gauche/droite.
7. Mettre le jeu en pause : ambiance et musique se coupent, les clics du HUD
   restent audibles.
8. Changer d'onglet ou cliquer hors de la fenêtre : plus aucun son ; au retour,
   l'ambiance reprend.
9. Régler les curseurs master/effets/musique dans les préférences : effet
   immédiat et persistance après rechargement.
10. Console navigateur : aucun avertissement WebAudio.

## 9. Limites connues

- WebAudio exige un geste : une partie lancée par URL (`?autostart`) reste
  silencieuse jusqu'au premier clic ou touche.
- Safari peut refuser `resume()` hors geste ; le prochain geste réessaie. Les
  versions sans `createStereoPanner` perdent le panoramique mais gardent le
  volume par distance.
- La musique n'a pas de bouton dédié : elle suit le volume « Musique » et le
  mute global. Elle reste volontairement très discrète.
- Les passages de véhicules sont approximatifs : détection par snapshot (5 Hz),
  pas de Doppler réel ni d'occlusion.
- L'écran de réglages mentionne encore « placeholder » pour les volumes ; le
  texte sera mis à jour avec la vague UI suivante.
