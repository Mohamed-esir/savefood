# Conventions du projet SaveFood

## Convention de commits (Conventional Commits)

Format : `type: description courte à l'infinitif ou au présent`

Types utilisés :
- `feat:` — nouvelle fonctionnalité (ex : feat: réservation d'un panier)
- `fix:` — correction de bug
- `docs:` — documentation uniquement
- `chore:` — tâches techniques sans impact fonctionnel (initialisation, config)
- `refactor:` — restructuration du code sans changement de comportement
- `test:` — ajout ou modification de tests
- `ci:` — pipeline CI/CD

Règles :
- Un commit = un seul sujet cohérent.
- Message court et clair, en français.
- Ne jamais commiter de code qui ne compile pas.

## Stratégie de branches

- `main` : branche stable, toujours fonctionnelle. On n'y développe jamais directement une fonctionnalité.
- Pour chaque tâche ou fonctionnalité : créer une branche dédiée depuis `main`.
  - Nommage : `feat/nom-court` (ex : `feat/reservation-panier`), `fix/nom-court`, `docs/nom-court`.
- Quand le travail est terminé et vérifié : fusionner la branche dans `main` (merge), puis supprimer la branche.

## Workflow type

1. `git checkout main` puis `git pull` — partir d'un main à jour.
2. `git checkout -b feat/ma-fonctionnalite` — créer sa branche.
3. Développer, commiter régulièrement avec la convention ci-dessus.
4. `git push -u origin feat/ma-fonctionnalite` — publier la branche.
5. Merge dans `main` quand c'est prêt.