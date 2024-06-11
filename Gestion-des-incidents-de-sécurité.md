# Gestion technique
Ce document a pour objectif de résumer les actions à prendre en cas d'incident de sécurité.

## Préparation
- Des sauvegardes sont faites quotidiennement par notre prestataire.
- Des sauvegardes internes sont faites une fois par semaine. Voir [Sauvegardes internes](https://github.com/MTES-MCT/histologe/wiki/Sauvegardes-internes)
- Des exercices sont faits régulièrement pour remettre en l'état une sauvegarde passée de la base de données.
- L'équipe technique s'engage à ce qu'il y ait toujours un des 4 développeurs disponible durant les jours ouvrés.

## Réaction
### Sauvegarde base de données
Si l'environnement est accessible :
- récupérer le dernier backup en date,
- en créer un autre en temps réel.

### Passer le mode maintenance
Afin d'éviter toute perte de données, si nécessaire, éditer les variables d'environnement suivantes :
- `MAINTENANCE_ENABLE`
- `MAINTENANCE_BANNER_ENABLE`
- `MAINTENANCE_BANNER_MESSAGE`

## Correction
Selon besoin :
- Réaliser un hotfix
- Rétablir la dernière version acceptable de la base de données
- Mettre à jour des composants

# Communication externe
Selon besoin :
- Communication spécifique aux Responsables territoires
- Communication à l'ensemble des personnes qui possèdent un compte sur la plateforme
- Communication à l'ensemble des utilisateurs du site (usagers compris)

# Post-mortem
Prendre le temps de faire un rapport d'incident en prenant le [modèle de Beta](https://doc.incubateur.net/communaute/gerer-sa-startup-detat-ou-de-territoires-au-quotidien/je-securise-mon-produit/gerer-une-fuite-de-donnees/modele-de-rapport-dincident).