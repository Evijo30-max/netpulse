# Plan de tests — NetPulse

Aucun test n'existe à ce jour : le dépôt ne contient qu'un squelette.

## Prévu

| Niveau | Ce qui sera vérifié | Outil envisagé |
| --- | --- | --- |
| Unitaire | briques de calcul et de parsing | à définir avec le langage retenu |
| Intégration | enchaînement des briques en local | à définir |
| Bout en bout | parcours principal de `docs/specifications.md` | à définir |

## Règles

- Un test qui échoue n'est pas désactivé : il est corrigé ou documenté comme limitation connue.
- Les tests ne dépendent ni d'un compte réel ni d'un équipement de production.
- Chaque PR future indiquera les tests lancés et leur résultat.
