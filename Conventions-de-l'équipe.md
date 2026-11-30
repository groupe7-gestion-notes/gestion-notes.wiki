# Conventions de l'équipe

## Branches (GitFlow)

- `main` : versions publiées, protégée.
- `develop` : intégration, protégée.
- `feature/<n° issue>-<sujet>` et `fix/<n° issue>-<sujet>` : créées depuis `develop`.
- `release/<version>` : préparation d'une version.
- `hotfix/<version>` : correctif en production, créé depuis `main`.

Personne ne pousse directement sur `main` ni sur `develop`.

## Messages de commit

Format Conventional Commits : `type(portée): description`.
Types : `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`.
Exemple : `feat(notes): moyenne pondérée`.
Un commit correspond à une modification logique.

## Pull requests et revues

1. Nettoyer la branche avant la revue : `git rebase -i develop`.
2. Ouvrir la PR vers `develop` avec `Closes #<n° issue>`.
3. Signaler dans la description si un outil d'IA a servi.
4. Une PR est relue et approuvée par un autre membre avant la fusion.

## Cercle des relectures

daodoz relu par alima-hub, alima-hub par Alossa23784, Alossa23784 par ANGE-DARLENE, ANGE-DARLENE par christelle-2006, christelle-2006 par daodoz.
