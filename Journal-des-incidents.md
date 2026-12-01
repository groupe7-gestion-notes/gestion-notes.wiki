# Journal des incidents

Chaque incident est décrit avec : le constat, les commandes utilisées et la correction.

## Incident 1 : les issues #1 à #16 ont été supprimées

Issue de suivi : #29

### Constat

Les 16 issues de départ du dépôt avaient disparu. L'API répondait que l'issue avait été supprimée :

    gh api repos/groupe7-gestion-notes/gestion-notes/issues/1
    -> HTTP 410 (This issue was deleted)

Les PR et les branches qui y faisaient référence (`Closes #1`, `feature/3-...`) pointaient donc vers des issues qui n'existaient plus.

### Commandes utilisées

Les issues étaient décrites dans le fichier `outils/issues.json` du dépôt. Elles ont été recréées avec `gh issue create` à partir de ce fichier, dans le même ordre, puis réassignées avec `gh issue edit --add-assignee`. Le décalage de numérotation est de +29 :

| Ancien numéro | Nouveau numéro | Sujet |
|---|---|---|
| #1 | #30 | Moyenne d'une liste vide |
| #2 | #31 | Ex aequo dans le classement |
| #3 | #32 | Moyenne pondérée |
| #4 | #33 | Mention « Excellent » |
| #5 | #34 | Admis / Ajourné |
| #6 | #35 | Option --tri |
| #7 | #36 | Export JSON |
| #8 | #37 | Statistiques de la promotion |
| #9 à #16 | #38 à #45 | README, organisation, hooks, CI, release, Pages, wiki, bonus IA |

Les PR concernées ont été corrigées pour référencer les nouveaux numéros (`Closes #NN`) et les branches de travail ont été recréées avec le bon numéro, par exemple `feature/35-option-tri` et `feature/37-statistiques-promotion`. Les anciennes branches devenues des doublons ont été supprimées avec `git push origin --delete`.

### Correction et leçon

- Les 16 issues ont été recréées, réassignées et rattachées aux PR.
- Le tableau Projects a été remis à jour avec les nouvelles issues.
- Les issues #30 à #44 sont toutes traitées et fermées.
- Leçon : le contenu des issues est gardé dans `outils/issues.json`, ce qui a permis de les recréer rapidement. Les numéros d'issue ne sont pas stables : ne jamais les recopier dans des noms de branche sans vérifier.

## Incident 2 : `develop` local en retard, tests cassés puis conflit au rebase

Issue de suivi : #66

### Constat

Sur ma branche `fix/42-notes-invalides`, `pytest` échouait à la collecte :

    ImportError: cannot import name 'exporter_json' from 'gestion_notes.export'

J'ai lancé `git rebase origin/develop`. Git s'est arrêté sur un conflit dans `gestion_notes/__main__.py` (invite `REBASE 1/2`). Les marqueurs `<<<<<<<` et `>>>>>>>` laissés dans le fichier provoquaient 48 erreurs de syntaxe avec `ruff`.

### Commandes utilisées

    git fetch origin
    git log --oneline -3 origin/develop
    git rebase origin/develop
    git rebase --abort
    git log --oneline origin/develop..fix/42-notes-invalides
    git switch -C fix/42-notes-invalides origin/develop
    git branch sauvegarde-develop-local develop
    git branch -f develop origin/develop
    pytest
    ruff check .

`git fetch` a montré que `origin/develop` était plus avancé (release 1.0.0 déjà fusionnée) que mon `develop` local. `git rebase --abort` a annulé le rebase. `git log origin/develop..fix/42-notes-invalides` a montré que ma branche ne portait aucun travail à moi, seulement des commits déjà intégrés par des pull requests (Git signalait « skipped previously applied commit »).

### Correction et leçon

- Au lieu de résoudre à la main un conflit sur des commits déjà fusionnés, j'ai abandonné le rebase et replacé ma branche sur `origin/develop`. Une branche de sauvegarde du `develop` local a été gardée avant de le réaligner.
- Après cela, `pytest` donnait 21 tests passés et `ruff` ne signalait aucune erreur. Le correctif a ensuite été fait sur une base saine (PR #63).
- Leçon : faire `git fetch` puis mettre `develop` à jour avant chaque nouvelle branche, ne jamais commiter sur `develop`, et vérifier le numéro d'une issue avant de l'écrire dans `Closes #...` (voir l'incident 1).

## Incident 2 : un nom en double dans le CSV écrase les notes (version 1.0.0)

Issue de suivi : #70, signalée par ANGE-DARLENE. Correction : PR #71 (vers main) et PR #72 (retour vers develop). Version publiée : v1.0.1.

### Constat

Dans la version publiée 1.0.0, `lire_csv` stockait chaque étudiant dans un dictionnaire indexé par son nom. Si le même nom apparaissait deux fois dans le fichier CSV, la deuxième ligne remplaçait la première sans aucun message : des notes disparaissaient en silence. Un test écrit avant la correction le montrait : une lecture de `Abena;12`, `Bella;10`, `Abena;15` ne levait aucune erreur.

### Commandes utilisées

Un bug dans la version publiée se corrige dans une branche `hotfix` créée depuis `main`, pas depuis `develop` :

    git switch main
    git pull
    git switch -c hotfix/1.0.1

Trois commits ont été faits, dans cet ordre : le test qui échoue sans la correction, la correction (`lire_csv` lève une `ValueError` si un nom est déjà présent), puis le passage à la version 1.0.1 dans `pyproject.toml` et `gestion_notes/__init__.py`. Le hook `commit-msg` a vérifié le format des messages. Puis :

    git push -u origin hotfix/1.0.1
    gh pr create --base main --head hotfix/1.0.1 ... --body "... Closes #70"
    gh pr review 71 --approve        (par une autre personne)
    gh pr merge 71 --merge
    git switch main
    git pull
    git tag -a v1.0.1 -m "Version 1.0.1 : refuse un nom en double dans le CSV"
    git push origin v1.0.1

Le tag a déclenché le workflow Release, qui a publié la release v1.0.1 automatiquement. Le workflow Pages avait démarré avant la création du tag : je l'ai relancé avec `gh run rerun`, et son journal affiche bien `(version v1.0.1)`.

### Report dans develop et conflit

Le hotfix a été reporté dans develop par une PR (#72). Elle présentait un conflit : pendant ce temps, develop avait reçu une autre correction dans les mêmes fichiers (messages clairs pour les notes invalides, PR #63). Sans force-push, j'ai fusionné develop dans la branche du hotfix :

    git switch hotfix/1.0.1
    git merge origin/develop

J'ai gardé les deux corrections dans `gestion_notes/lecture.py` et `tests/test_lecture.py`, vérifié avec `python -m pytest -q` (24 tests) et `python -m ruff check .`, puis commité et poussé. La CI est repassée au vert, la PR a été ré-approuvée par une autre personne, puis fusionnée.

### Correction et leçon

- Un nom en double déclenche maintenant une erreur qui indique la ligne et le nom.
- La version 1.0.1 est publiée (release et tag `v1.0.1`), le site affiche cette version, et main et develop contiennent la correction.
- Leçon : poser le tag avant que le workflow Pages ne construise la page, sinon la page affiche l'ancienne version et il faut relancer le workflow. Un hotfix doit aussi être reporté dans develop rapidement pour limiter les conflits.