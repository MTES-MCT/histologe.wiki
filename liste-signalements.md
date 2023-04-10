# Liste des signalements
Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle agent ou supérieur

La liste des partenaires est accessible depuis le BO (/bo/partenaires) via le menu **Signalements > Liste** ou depuis le tableau de bord en cliquant sur les cartes.

Elle reprend la liste des signalements : 
- Pour les agents et admin partenaire : tous les signalements du partenaire 
- Pour les responsables territoire : tous les signalements de son territoire
- Pour les super admin : tous les signalements de tous les territoires

## Filtres
Différents filtres sont disponibles en fonction des rôles. Un rôle supérieur aura accès aux filtres des rôles inférieurs.     

### Tous les rôles
| Champ | Description | Options
| :--- | :--- |  :---
| Recherche | champ recherche libre | recherche sur le nom de l'occupant ou du tiers déclarant / L'email de l'occupant ou du tiers / La référence du signalement 
| Statut | Filtre sur statut du signalement | Nouveau / En cours / Fermés
| Commune | La liste des communes et arrondissements | ordre alphabétique 
| Etiquettes | la liste des étiquettes disponibles pour les signalements | ordre alphabétique
| Parc | Si le logement est un logement social ou non | Public / Privé / Tous 
| Déposé le | Date de dépôt du signalement | Date picker
| Allocataire | Filtre si l'occupant est bénéficiaire de la CAF ou MSA | Non / CAF / MSA / Tous
| Déclarant | permet de connaître le type de déclarant | Occupant / Tiers / Professionnel / Tous
| Enfants de - 6 ans | / | Oui / Non / Tous
| Date du dernier suivi | Date du dernier suivi non automatique | Date picker
| Non décence énergétique | Uniquement si le partenaire a la compétence et sur les territoires d'expé | Non / A vérifier / Avérée / Pas de NDE / Tous
| Procédure estimée | permet de filtrer sur la préqualification de procédure calculée depuis la criticité | Suspicion Non décence/RSD / Suspicion Insalubrité / Suspicion manquement à la salubrité
| Danger occupant | Indique si un danger potentiel pour l'occupant a été repéré | Oui / Non / Tous
| Visite | Filtre en fonction du statut de la visite | A planifier / Programmée / Réalisée

### Responsable territoire
- Statut du signalement : on ajoute les signalements refusés
- Partenaires : la liste des partenaires du territoire par ordre alphabétique

### Super Admin
- Partenaire : si un territoire est sélectionné, le filtre se met à jour avec uniquement les partenaires du territoire sélectionné
- Commune : si un territoire est sélectionné, le filtre se met à jour avec uniquement les communes du territoire sélectionné
- Etiquettes : si un territoire est sélectionné, le filtre se met à jour avec uniquement les étiquettes du territoire sélectionné

| Champ| Type de champ | Agent | Admin partenaire | Resp. territoire | Super Admin | 
| :--- | :---- | :---: | :---: | :---: | :---:
| Recherche | Champ de recherche libre | O | O | O | O
| Territoire | Dropdown liste des territoires classés par numéro de département -> sélection unique | N | N | N | O
| Statut | Dropdown liste des types par ordre alphabétique -> sélection unique | Oui | Oui
| Compétences | Dropdown liste compétences par ordre alphabétique -> sélection unique | Oui | Oui

### Tableau / infos
| Colonne | Desc. | Tri | Commentaire|
| :--- | :---- | :---- | :---|
|  |  |  |  