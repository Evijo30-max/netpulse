# Architecture cible — NetPulse

Diagramme **cible**, non implémenté.

```mermaid
flowchart LR
  A[Équipements réseau] -->|SNMP / LLDP| B[Collecteur NetPulse]
  B --> C[(Relevés)]
  C --> D[API HTTP]
  D --> E[Interface web]
  B -.état des liens.-> D
```

## Rôles

| Composant | Rôle | État |
| --- | --- | --- |
| Collecteur | interroge les équipements, normalise les réponses | non implémenté |
| Relevés | conserve topologie et états dans le temps | non implémenté |
| API HTTP | expose topologie courante et historique | non implémenté |
| Interface web | affiche la carte et les changements | non implémenté |

## Contraintes pressenties

- la collecte doit rester tolérante aux équipements qui ne répondent pas ;
- le format des relevés doit être stable pour permettre un historique lisible ;
- aucune donnée d'un réseau réel ne doit être versionnée dans ce dépôt.
