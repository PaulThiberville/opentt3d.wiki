# Jouer

## HUD

- **Barre supérieure** : entreprise, trésorerie, flux du jour, date, vitesse,
  qualité, news.
- **Minimap** : carte, villes, industries, gares, véhicules et cadre caméra ;
  clic pour recentrer.
- **Barre d'outils** : Routes, Rails, Gares, Dépôts, Signaux.
- **Panneau de sélection** : véhicule, ville, industrie, gare ou tuile.
- **Pause** : Échap, sauvegarde, réglages, retour menu.

## Construire

### Routes et rails

1. Cliquer sur **Routes** ou **Rails**.
2. Cliquer sur une tuile ou glisser d'une tuile à l'autre.
3. Le tracé en L est choisi selon l'axe dominant ; le fantôme indique
   valide/invalide et le coût.
4. Relâcher pour construire. Échap quitte, clic droit annule le drag,
   Ctrl+Z démolit le dernier tronçon.

Coûts indicatifs (aperçu) : route 120 £/tuile, rail 400 £/tuile, démolition
40 £/tuile, terrassement 80 £ par demi-niveau. Le moteur réel reste l'autorité
finale.

### Gares

- **Gare ferroviaire** : choisir quais (1–8), longueur (1–16), orientation
  (bouton ou `R`) et mode passage.
- **Gare routière** : une tuile ou passage.
- Le fantôme montre l'emprise multi-tuiles et les quais.

### Dépôts et signaux

- **Dépôt** route/rail : orientation automatique vers la voie voisine ou forcée.
- **Signal** : bloc simple sur une voie existante.
- L'état rouge/vert affiché est cosmétique pour l'instant.

## Véhicules

- Cliquer sur un **dépôt** ouvre son catalogue (bus, camions, trains) avec
  coût, capacité, vitesse et entretien.
- Acheter un véhicule le sélectionne ; il apparaît dans le dépôt.
- **Ajouter une gare** dans la tournée : armer le bouton puis cliquer une gare
  ou un dépôt sur la carte.
- Démarrer/arrêter/vendre depuis le panneau véhicule.
- En mode mock, le véhicule parcourt réellement sa tournée et génère du revenu.
  En mode WASM, les commandes sont envoyées au moteur ; le catalogue de modèles
  reste à aligner sur les modèles OpenTTD.

## Économie et IA

- Le mode WASM crée une entreprise locale et, si demandé, des entreprises IA
  qui construisent leurs lignes de bus.
- Climat, année, difficulté, nombre d'IA et nombre cible de villes/industries
  sont transmis au moteur (les villes/industries sont des cibles).
- Le mode mock crée deux entreprises de démonstration et des dépôts.

## Sauvegarder et charger

- **Pause → Sauvegarder** ou **Charger une sauvegarde**.
- Les sauvegardes vivent dans **IndexedDB** (local au navigateur) ; rien n'est
  envoyé sur un serveur.
- Autosave toutes les 5 min ou 9 000 ticks, 3 slots glissants.
- Export/import : `.ot3s` pour le moteur WASM, `.json` pour le mock.
- Taille maximale 32 Mio par sauvegarde.

## Choisir le moteur

- **Nouvelle partie → Moteur** ou **Préférences → Moteur** : « Mock (démo) »
  (instantané, parfait pour découvrir) ou « OpenTTD réel (expérimental) »
  (vraies villes, industries et économie OpenTTD en WebAssembly).
- Le choix est enregistré dans le navigateur. `?engine=mock|wasm` dans l'URL
  reste prioritaire et verrouille le sélecteur.
- Si les artefacts WASM ne sont pas publiés, l'option est désactivée avec une
  explication ; le mode mock reste toujours disponible.
- Une sauvegarde garde le moteur avec lequel elle a été créée ; en réseau, le
  moteur est figé par l'hôte (`StartInfo`).
- Après un `npm run engine:build`, rechargez la page pour réactiver l'option.

## Panneaux ville, industrie et gare

- Cliquez une ville, une industrie ou une gare pour ouvrir son panneau.
- Ville : population, croissance, satisfaction, bâtiments, gares et industries
  proches (cliquables).
- Industrie : production, stock par cargo, transporté, gares et véhicules
  desservants.
- Gare : entreprise, type, attente par cargo, emprise, véhicules desservants.
- **Échap** ferme le panneau sans mettre la partie en pause. Les entrées
  « proches / desservies / véhicules » recentrent la carte ou ouvrent l'objet.
- Le financement de route locale et la subvention d'industrie ne sont pas
  encore exposés par le moteur : les boutons sont désactivés avec explication.

## Rapports et listes

- La barre haute ouvre **Finances**, **Véhicules** et **Statistiques**.
- Finances : trésorerie, revenus/dépenses, valeur d'entreprise, classement et
  parts de marché, alertes de faillite. Les prêts et catégories détaillées
  apparaissent dès que le moteur les expose.
- Véhicules : liste filtrable par type, statut, bénéfice et âge, avec les
  actions disponibles sur l'entreprise locale.
- Statistiques : production et transport par industrie, population des villes.
- Les actions non supportées par le protocole sont désactivées avec explication ;
  aucune dépense n'est inventée côté UI.

## Caméra et mode photo

- L'intro cinématique de début de partie dure ~4 secondes et se coupe au clic
  ou à une touche. Elle se désactive dans **Préférences → Intro cinématique** et
  ne joue jamais si le système demande moins d'animations.
- **P** ou le bouton 📷 ouvre le **mode photo** : le jeu se met en pause, l'UI
  disparaît, la caméra orbite librement.
- **1 / 2 / 3** : presets carte, rue, train. **C** : capture PNG téléchargée.
  **P / Échap** : sortie et reprise (sauf si le jeu était déjà en pause).
- Le mode photo ne met pas la simulation en pause en multijoueur.

## Cycle jour/nuit et réglages

- Le cycle jour/nuit est **purement visuel** : il n'a aucun effet sur l'économie,
  les véhicules ou les constructions. C'est une ambiance.
- Une journée visuelle complète dure **2 minutes** par défaut. L'heure se fige
  quand la partie est en pause.
- **Préférences → Cycle jour/nuit** : on peut désactiver le cycle (l'heure est
  alors figée à midi) et régler la durée d'un cycle de 30 à 900 secondes.
- Le réglage est enregistré dans le navigateur et s'applique immédiatement, en
  jeu comme au menu.
- Les autres réglages (qualité de rendu, volumes, langue) vivent au même
  endroit. Les volumes pilotent l'audio procédural ; la qualité ajuste ombres,
  distance d'affichage, végétation et post-processing.

## Audio

- Sons procéduraux WebAudio : interface, construction, véhicules, argent, alertes.
- Ambiance : vent, eau, oiseaux le jour, grillons la nuit, musique discrète.
- Bouton mute dans le HUD ; volumes master/effets/musique dans les réglages.
- Le son démarre au premier geste (contrainte navigateur) et se coupe quand
  l'onglet perd le focus.
- Détails : [Audio](Audio).

## Limites actuelles

- Ponts, tunnels et signaux avancés non disponibles.
- Refit et ordres avancés (plein chargement, transfert, conditions) non faits.
- Modèles 3D de gares/dépôts encore génériques (tuile + auvent).
- Pas encore d'entreprises distinctes par joueur en réseau.
- Mobile/tactile non optimisé.
