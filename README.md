# NetPulse

![statut](https://img.shields.io/badge/statut-en_conception-f59e0b)

> **Projet en conception.** Aucune fonctionnalité n'est implémentée : ni collecte, ni API, ni interface. Ce dépôt contient le cadrage, l'architecture cible et un squelette vide.

## Objectif

Cartographier une topologie réseau (équipements et liens) et suivre l'état des liens en temps réel dans une interface web.

## Périmètre prévu (v0)

- découvrir les équipements d'un sous-réseau et les liens entre eux ;
- interroger périodiquement leur état ;
- afficher la topologie et signaler les changements d'état.

Hors périmètre pour l'instant : supervision applicative, alerting, multi-site.

## Ce qui existe aujourd'hui

- [x] cadrage et architecture cible dans `docs/`
- [ ] collecte SNMP
- [ ] stockage des relevés
- [ ] API de lecture
- [ ] interface web

Le code de `src/netpulse/` ne contient que des signatures qui lèvent `NotImplementedError`.

## Stack envisagée

Python pour la collecte, une API HTTP, un front React. Ces choix sont indicatifs : aucun prototype ne les a encore validés (voir `docs/choix-techniques.md`).

## Documentation

| Fichier | Contenu |
| --- | --- |
| `docs/specifications.md` | objectif, périmètre, questions ouvertes |
| `docs/architecture.md` | architecture cible (diagramme) |
| `docs/choix-techniques.md` | options envisagées et points à trancher |
| `docs/roadmap.md` | étapes prévues |
| `docs/plan-de-tests.md` | stratégie de test prévue |
| `CONTRIBUTING.md` | comment contribuer |

## Licence

Aucune licence n'est encore choisie.
