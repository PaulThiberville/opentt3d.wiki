# Agents

Ce projet est développé par des agents travaillant en **vagues parallèles**,
chacun dans un **worktree Git** isolé. Ce page définit le protocole. Tout agent
doit la lire avant de commencer.

## 1. Règles d'or

1. **Une issue = un périmètre = une branche = une PR.**
2. **Worktree obligatoire** : ne jamais travailler directement dans le clone
   principal ni sur `main`/`develop`.
3. **Documentation dans le wiki uniquement.** Aucun `.md` ajouté au dépôt.
4. **Ne pas pousser ni ouvrir de PR** sauf instruction explicite du chef de
   projet ; rendre les commits sur la branche locale et rapporter.
5. **Ne pas toucher aux fichiers d'un autre agent.** En cas de besoin, le
   signaler dans le rapport.
6. **Tests et typecheck verts** avant de rendre.
7. **Décider plutôt que bloquer** : en cas d'ambiguïté mineure, prendre la
   décision la plus conservatrice, la documenter dans le rapport, et continuer.
   Les vraies questions de design remontent au chef de projet.

## 2. Cycle d'une vague

```
Chef de projet
  ├─ crée/actualise les issues + critères d'acceptation
  ├─ crée un worktree par agent (branche detached sur develop)
  ├─ lance les agents en parallèle (background)
  │
Agents
  ├─ créent leur branche feat/<issue>-slug
  ├─ lisent le wiki + l'issue + le code existant
  ├─ implémentent, testent, committent
  └─ rendent un rapport (fichiers, tests, blocages, notes wiki)
  │
Chef de projet
  ├─ relit les diffs, lance CI/tests
  ├─ pousse les branches, ouvre les PR vers develop
  ├─ merge (squash) après revue
  ├─ met à jour le wiki + ferme les issues
  └─ prépare la vague suivante
```

## 3. Worktrees

Création (outil OpenCode ou Git) :

```bash
git worktree add -b feat/42-sujet ../wt-42 develop
cd ../wt-42
npm install
```

Règles :

- Un worktree par agent et par vague.
- `node_modules` n'est pas partagé : lancer `npm install`.
- Ne pas supprimer un worktree avec des commits non poussés.
- À la fin : le chef de projet pousse/merge, puis nettoie.

## 4. Branches et commits

| Type | Préfixe | Exemple |
|---|---|---|
| Fonctionnalité | `feat/` | `feat/16-scene-threejs` |
| Correctif | `fix/` | `fix/37-turn-timeout` |
| Spike | `spike/` | `spike/8-openttd-wasm` |
| Outillage | `chore/` | `chore/4-eslint` |

Format des commits : `type(scope): description` en français ou anglais, une
ligne de sujet ≤ 72 caractères, corps si nécessaire. Commits atomiques.

## 5. Définition de terminé (DoD)

Une tâche n'est terminée que si :

- [ ] les critères d'acceptation de l'issue sont remplis ;
- [ ] `npm run typecheck` passe ;
- [ ] `npm test` passe (nouveaux tests inclus) ;
- [ ] `npm run build` passe ;
- [ ] le comportement est vérifié manuellement ou par un test ;
- [ ] aucun secret, binaire lourd ou asset propriétaire n'est ajouté ;
- [ ] les notes pour le wiki sont fournies dans le rapport ;
- [ ] les commits sont propres et la branche est à jour sur `develop`.

## 6. Périmètres et conflits

- Le chef de projet attribue des répertoires précis par agent.
- Un agent ne modifie pas `package.json`, `.github/`, `src/engine/protocol.ts`
  ou le wiki sans autorisation.
- Si deux agents doivent toucher le même fichier, le chef de projet séquence les
  vagues ou découpe le fichier.
- Les générations de code (wasm, assets) sont gitignorées.

## 7. Rapport de fin d'agent

Format attendu (en français) :

```
## Branche
feat/… @ <sha>

## Livré
- fichiers + rôle
- commandes exactes pour reproduire

## Vérifications
- typecheck : OK/KO (sortie)
- tests : x/y (sortie)
- build : OK/KO
- captures : URL

## Limites / blocages
- …

## Notes pour le wiki
- décisions, pièges, commandes, budgets

## Suites proposées
- issues à ouvrir/préciser
```

## 8. Escalade

Remonter immédiatement au chef de projet si :

- une dépendance externe est indisponible (Docker, relais, upstream) ;
- un choix change le contrat `protocol.ts` ou l'architecture ;
- une tâche dépasse largement son périmètre ;
- une faille de sécurité ou de licence est suspectée.

Ne pas attendre : continuer sur les parties non bloquées et documenter.

## 9. Qualité et sécurité

- Pas de `eval`, pas d'injection de HTML non échappé.
- Valider toute entrée réseau (taille, type, version, débit).
- Pas de télémétrie, pas de compte, pas de cookies publicitaires.
- Les sauvegardes importées sont non fiables : borner la taille et parser
  défensivement.
- **Caches CI : 1 heure maximum.** Ne jamais activer un cache persistant sans
  clé horaire ; le workflow `cache-cleanup` purge les caches de plus d'une heure
  pour préserver le quota Actions du propriétaire.
- Les captures d'écran peuvent être uploadées via le skill `agent-storage` et
  référencées en Markdown dans les rapports/PR.

## 10. Outils utiles

```bash
gh issue view <n> --repo PaulThiberville/opentt3d
gh issue list --repo PaulThiberville/opentt3d --milestone "M1 — Moteur headless WASM"
gh pr create --base develop --head feat/<n>-slug
npm run typecheck && npm test && npm run build
```

## 11. Ce que le chef de projet fait

- Tranche les décisions et les consigne dans [Décisions](Decisions).
- Maintient le backlog, les milestones et les priorités.
- Découpe les vagues, crée les worktrees, lance et relit les agents.
- Merge vers `develop`, publie `main`, met à jour le wiki et le
  [Journal](Journal).
- Ne laisse pas s'accumuler les questions : une question = une décision ou une
  issue.
