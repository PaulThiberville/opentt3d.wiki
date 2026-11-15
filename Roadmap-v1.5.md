# Roadmap v1.5 — parité gameplay cœur

Objectif : combler les **mécaniques de gameplay** manquantes par rapport à
OpenTTD, sans viser le modding avancé. La v1.0 est jouable ; la v1.5 doit donner
la profondeur d'un vrai Transport Tycoon.

Milestone GitHub : <https://github.com/PaulThiberville/opentt3d/milestone/7>

Vue d’ensemble des fonctionnalités : [Parité OpenTTD](Parite-OpenTTD).

## Périmètre inclus

### Infrastructure
- Ponts routiers et ferroviaires (matériaux, portées, pentes, coût, rendu).
- Tunnels routiers et ferroviaires.
- Signalisation réelle : block, path, entrée, sortie, combiné, sens unique.
- Types de rail (rail, monorail, maglev), électrification et conversion.
- Terrassement, nivellement, arbres, canaux, écluses, aqueducs.
- Passages à niveau.
- Décor hors-limites : jupe de terrain, océan étendu et horizon, pour éviter
  l'effet « carré de carte dans le vide » (#174).
- Correctifs visuels : eau jamais au-dessus du terrain (#176), raccords de
  route aux jonctions (#181), bâtiments variés (#177), mobilier urbain (#178),
  poussière de construction discrète (#179), vignettes véhicules au dépôt (#180).

### Véhicules et ordres
- Refit de cargaison (capacité, coût, perte).
- Ordres avancés : plein chargement, transfert, déchargement, sans chargement,
  conditionnels, saut, partage/duplication de tournée.
- Horaires, autostart, temps d'attente.
- Fiabilité, pannes, entretien, service dépôt, autoreplace.
- Groupes et listes de véhicules avec actions groupées.

### Économie et monde
- Prêts, intérêts, valeur d'entreprise, faillite, inflation, difficulté.
- Autorité locale : routes/bâtiments, publicité, rachat de droits.
- Subventions de gares/industries.
- Chaînes de cargos complètes, production dynamique, paiements distance/temps,
  taux de service.
- IA concurrentes réelles et classement.
- Désastres et options de monde (optionnels).

### UI et plateformes
- Finances détaillées, graphiques, classement, statistiques.
- Écrans réseau entièrement FR/EN.
- Mobile/tactile.
- Desktop Windows/Linux (builds manuels).

## Hors périmètre v1.5 (v2.0)
- NewGRF, GRF personnalisés, import de sets graphiques.
- GameScript / NoAI scripting, API de mods.
- Éditeur de scénario complet et import de heightmaps.
- Serveur dédié autonome, matchmaking central, classements en ligne.
- Parité 1:1 avec tous les réglages et toutes les IA d'OpenTTD.

## Phasage

| Vague | Contenu | Issues |
|---|---|---|
| 1 — Construire | Ponts, tunnels, terrassement, canaux, passages à niveau | #154, #155, #158, #159 |
| 1 — Réseau | Signaux avancés, types de rail, électrification | #156, #157 |
| 1 — Exploitation | Refit, ordres avancés, horaires | #160, #161, #162 |
| 1 — Économie | Prêts, autorité locale, cargos, IA | #165, #166, #167, #168 |
| 1 — UI | Finances, graphiques, groupes/listes | #164, #169 |
| 1 — Présentation | Décor hors-limites, océan étendu, horizon | #174 |
| 2 — Finition visuelle | Eau, routes, bâtiments, props, particules, vignettes | #176–#181 |
| 2 — Finition | Fiabilité, autoreplace, désastres, mobile, desktop, i18n | #163, #170, #171, #172 |
| 3 — Validation | Build WASM, tests E2E étendus, perf, release v1.5 | — |

## Critères de sortie

- Toutes les issues du milestone fermées ou explicitement reportées.
- Ponts, tunnels, signaux avancés et électrification utilisables en WASM.
- Un scénario de test « réseau complexe » : gare, pont, tunnel, signal path,
  électrification, refit, ordre conditionnel, prêt, subvention.
- Sauvegardes compatibles v1.0 → v1.5 (migration documentée).
- Multijoueur déterministe avec les nouvelles commandes.
- 60 fps en medium sur 256×256 ; budgets perf verts.
- E2E : parcours construction avancée + économie + réseau.
- Documentation utilisateur à jour dans le wiki.
