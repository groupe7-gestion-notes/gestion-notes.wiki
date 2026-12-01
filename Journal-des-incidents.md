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
