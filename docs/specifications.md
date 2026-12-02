# Spécifications — NetPulse

## Problème visé

Sur un petit réseau, l'état des liens se lit équipement par équipement. NetPulse vise une vue unique : quels équipements existent, comment ils sont reliés, et quels liens sont tombés.

## Objectifs de la v0

1. Construire une carte des équipements et des liens d'un sous-réseau donné.
2. Rafraîchir l'état des liens à intervalle régulier.
3. Afficher la carte et l'historique des changements d'état.

## Non-objectifs (v0)

- supervision applicative (services, HTTP, bases de données) ;
- envoi d'alertes (mail, SMS, webhook) ;
- gestion multi-sites et découverte inter-domaines.

## Questions ouvertes

- Quels protocoles de découverte retenir (LLDP, CDP, table ARP, SNMP) selon le matériel réellement disponible ?
- Faut-il stocker l'historique complet des états ou seulement les transitions ?
- Authentification de l'interface : locale ou déléguée ?
- Quel volume d'équipements la v0 doit-elle supporter ?

Ces points ne sont pas tranchés : aucune décision n'est prise sans un prototype sur du matériel réel.
