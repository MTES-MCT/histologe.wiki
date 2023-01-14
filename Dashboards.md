Le tableau de bord permet à l'utilisateur de suivre son activité et d'accéder rapidement aux signalements nécessitant son intervention.     
Chaque rôle a des objectifs différents : 
- [L'agent & l'admin partenaire](https://github.com/MTES-MCT/histologe/wiki/Dashboards#tableau-de-bord-agent) : veut piloter les signalements dont il est en charge pour son partenaire
- [Le responsable territoire](https://github.com/MTES-MCT/histologe/wiki/Dashboards#tableau-de-bord-responsable-territoire) : veut piloter son territoire et suivre l'activité de ses partenaires
- [Le super admin](https://github.com/MTES-MCT/histologe/wiki/Dashboards#tableau-de-bord-super-admin) : veut avoir une vision globale de tous les territoires

## Tableau de bord Agent
**Les infos concernent uniquement les signalements affectés au partenaire**

Bandeau statistiques (non cliquable) : 
- Nombre de nouveaux signalements affectés = affectations statut nouveau
- Nombre de signalements en cours = signalement en cours avec affectation acceptée
- Nombre de signalements fermés = signalements avec statut clôturés pour le partenaire
- Nombre de signalements refusés = signalements pour lesquelles le partenaire a refusé l'affectation
- Nombre de suivis moyens = moy. du nb. de suivis renseignés par le partenaire sur ses signalements

Titre de la page : Bonjour {prénom}
Sous titre : Bienvenue sur votre tableau de bord ! 

**Accès rapide**
- Nouvelles affectations : 
    - Accès : listing des signalements filtré sur les nouvelles affectations pour le partenaire
    - Compteur : nb de nouvelles affectations -> mis à jour quand les affectations sont acceptées ou refusées
    - Couleur compteur : orange terre battue
- Nouveaux suivis : 
    - Accès : listing des signalements filtré sur ceux ayant eu un au moins un suivi non-automatique (saisi par un partenaire ou l'usager) depuis la dernière visite sur le suivi
    - Compteur : nb de signalements avec nouveau suivi -> mis à jour à la visite de la page signalement (même système que pour les notifs)
    - Couleur compteur : bleu info
- Sans suivi : 
    - Accès : Listing des signalement filtré sur les signalements sans nouveau suivi non-automatique depuis 30 jours ou plus
    - Compteur : Nb de signalements sans suivi -> mis à jour quand nouveau signalement
    - Couleur compteur : bleu info
- Tous les signalements
    - Accès : Listing des signalements non filtré
    - Compteur : Aucun

## Tableau de bord Admin partenaire
**Les infos concernent uniquement les signalements affectés au partenaire**

--> Idem à l'agent avec 2 infos supplémentaires dans le bandeau statistiques : 
- Nombre de comptes actifs au sein du partenaire
- Nombre de comptes inactifs au sein du partenaire

## Tableau de bord Responsable territoire

## Tableau de bord Super Admin