# Time Bomb Org

Organisation du projet Time Bomb Mobile. La présentation publique est disponible sur le [profil de l’organisation](profile/README.md).

## Contribuer

Après avoir cloné ce dépôt, active le contrôle local des messages de commit :

```sh
mise run setup
```

Cette commande est à lancer une fois dans chaque clone. Elle configure le hook
`commit-msg` fourni par `.githooks/`. Les nouveaux commits doivent suivre le
format `type(scope): description`, par exemple `feat(core): add round timeout`.
Le scope est facultatif. Types acceptés : `feat`, `fix`, `docs`, `style`,
`refactor`, `perf`, `test`, `build`, `ci`, `chore` et `revert`. Les commits de
merge générés par Git sont acceptés tels quels.

## Environnement de développement

Installer mise **2026.10.17**, Git et Bash. Sous Windows natif, utiliser Git Bash
(Git for Windows) ; sous WSL, installer mise et Git Linux dans la distribution.
Si `MISE_BASH_PATH` est défini, il doit pointer vers Git Bash, pas le lanceur WSL.
Examiner `mise.toml`, puis lancer :

```sh
mise trust
mise run doctor
mise run setup
```

Le setup est idempotent et active uniquement les hooks déjà fournis dans ce
clone, y compris dans un worktree Git. Aucun SDK applicatif n'est installé et
aucun lockfile vide n'est ajouté. `mise tasks ls` liste les tâches.

Tests de l'outillage : `bash tests/tooling/setup.sh`.

Le workflow **Mise setup validation** teste Linux, macOS, Windows Git Bash
et WSL lorsqu'une PR quitte le brouillon, ou à la demande. Pour reproduire les
contrôles dans un checkout de test : `bash scripts/validate-mise.sh`. Les
opérations de setup sont effectuées dans des clones temporaires, supprimés en
fin de validation.

## Titres de PR et notes de release

Le workflow partagé `check-jira-pr-title.yml` exige un titre de PR de la forme
`type(scope): description [CLÉ-JIRA]`, par exemple
`feat(core): handle timeout [SCRUM-123]`. Le type suit la même règle que le
hook `commit-msg`. Le titre `Revert "<titre d'origine>"` proposé par le bouton
*Revert* de GitHub est aussi accepté ; la clé Jira du titre d'origine suffit.

Le workflow partagé `label-pr.yml` pose le label de type déduit de ce titre et
retire les autres labels de type quand le titre change. Il ne touche à aucun
autre label et ignore les PR Dependabot ou portant le label `dependencies`.

| Type | Label |
|---|---|
| `feat` | `enhancement` |
| `fix` | `fix` |
| `docs` | `documentation` |
| `ci`, `build` | `ci/cd` |
| `test` | `test` |
| `revert`, ou titre `Revert "…"` de GitHub | `revert` |
| `style`, `refactor`, `perf`, `chore` | aucun |

Les labels doivent déjà exister dans le dépôt. Pour activer l'étiquetage, ajoute
`.github/workflows/label-pr.yml` :

```yaml
name: PR type label

on:
  pull_request:
    types: [opened, edited, reopened]

permissions:
  pull-requests: write

jobs:
  label:
    uses: Time-Bomb-Org/.github/.github/workflows/label-pr.yml@main
```

Pour classer les notes de release générées par GitHub, copie
[`templates/release.yml`](templates/release.yml) tel quel dans
`.github/release.yml`. GitHub ne lit pas ce fichier depuis ce dépôt : chaque
dépôt garde sa copie, à garder identique au modèle.
