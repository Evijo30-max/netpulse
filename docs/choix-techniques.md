# Choix techniques — NetPulse

Les choix ci-dessous sont **pressentis**, pas validés : aucun prototype n'a encore été écrit.

## Langage de collecte : Python

- Riche en bibliothèques SNMP et en outils de parsing.
- Confortable pour un prototype rapide.

À vérifier : comportement sur un réseau large et coût d'un scan périodique.

## Protocole : SNMP en priorité

- Standard sur le matériel d'entreprise.
- Complété par LLDP/CDP pour les voisins quand disponible.

À trancher : version SNMP et stratégie d'identifiants (aucun secret ne sera commité).

## Interface : React

- Cohérent avec les autres projets du même auteur.
- Rendu de graphe à évaluer (librairie de topologie ou rendu SVG maison).

## Écarté pour l'instant

- Agent installé sur chaque machine : trop intrusif pour le périmètre visé.
