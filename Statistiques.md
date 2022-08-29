# Statistiques

La page statistiques doit permettre aux utilisateurs de visualiser les statistiques globales de leurs signalements.

**Chemin d'accès** : BO > Données chiffrées > Statistiques  
**Rôles concernés** : Tous

## Principes

Chaque rôle a accès à la page statistiques.  
En fonction du rôle de l'utilisateur, les statistiques affichées ne concernent pas les mêmes signalements.

| Rôle | Statistiques affichées | 
| :--- | :--- |
| Super Admin | Toutes les statistiques de tous les signalements de tous les territoires
| Responsable territoire | Les statistiques de tous les signalements de son territoire
| Admin partenaire | Les statistiques des signalements de son partenaire
| Agent | Les statistiques de ses signalements


## Filtres 
Des filtres sont mis à disposition des utilisateurs. Ils varient en fonction du rôle.
| Filtre | Description | Par défaut | Rôles concernés
| :--- | :--- | :---: | :---: 
| Territoire | Liste les territoires déployés (par ordre alphabétique) | Aucun sélectionné | SA (Super Admin)
| Communes | Liste les communes du territoire par ordre alphabétique. Si SA, on affiche toutes les communes de tous les territoires. | Toutes sélectionnées | Tous
| Statut | Permet de filtrer en fonction du statut du signalement | "Tous" sélectionné | Tous
| Etiquettes | Liste des étiquettes disponibles sur les signalements pour un territoire. Si SA, on affiche toutes les étiquettes | Aucune sélectionnée | Tous
| Type | Filtre selon le type de logement public ou privé. Si "logement social" = oui > parc public. Si "logement social" = non > parc privé. Sinon, "non renseigné" | "Tous" sélectionné | Tous
| Date | Permet de sélectionner une plage de date (sélection sur la date de création du signalement) | Mois précédent (du premier au dernier jour du mois précédent celui en cours) | Tous
| Case signalements refusés | Case à cocher permettant de comptabiliser les signalements qui ont été refusés par les responsables de territoire | Décochée | SA, Responsable territoire

Un bouton ***Tout réinitialiser*** permet de remettre tous les filtres à leur état initial et d'actualiser les résultats de la page.

## Affichage
L'affichage varie en fonction des rôles et des types de graphiques.
Un [prototype interactif](https://xd.adobe.com/view/5d841ce9-b073-4721-95b8-1ea0d318a576-08d7/) est disponible sur Adobe XD. 

### Affichage des données absolues


| Nom | Description | Type de donnée | Rôles concernés
| :--- | :--- | :---: | :---: |
| Nb. signalements | Le nombre de signalements total | Nombre entier | Tous
| Criticité moyenne | La moyenne des criticités des signalements | Pourcentage arrondi à l'entier | Tous
| Délai validation moy. | Moyenne de la différence entre la date de dépôt du signalement et sa date de validation par un responsable territoire. | Nombre décimal arrondi au dixième. | Tous
| Délai clôture moy. | Moyenne de la différence entre la date de dépôt du signalement et le passage du signalement au statut "fermé". | Nombre décimal arrondi au dixième. | Tous
| Répartition par partenaire | Tableau reprenant le nombre de signalements par partenaire avec, pour chaque partenaire : le nombre total de signalements, le pourcentage + nombre de signalements en attente, le % + nbr. de signalements en cours, le % + nbr. de signalements clôturés. | Nombres entiers et pourcentages arrondis à l'entier | SA, Responsable territoire

### Affichage des données en graphiques

| Nom | Type de graphique | Description | Rôles concernés
| :--- | :---: | :--- | :---: |
| Nombre total de signalements | Graphique en aires | Nombre de signalements sur une période donnée. | Tous
| Répartition par statut | Graphique en secteurs (camembert) | Nbr. de signalements par statuts. | Tous
| Répartition par criticité | Diagramme circulaire (donut) | Nbr. de signalements par score de criticité. Ils sont rassemblés en 4 tranches de criticité : <à 25% / de 25 à 50%   / de 51 à 75% / > à 75% | Tous
| Visite effectuée | Diagramme circulaire (donut) | Nbr. de signalements en fonction du statut de la visite | Tous
| Répartition par famille de désordres | Diagramme en bâtons | Nombre de signalements par catégorie de désordres (cf. les catégories sur le formulaire FO) | Tous
| Désordres les plus renseignés | Diagramme en bâtons | Le nombre de signalements pour les 5 critères les plus renseignés sur la période (du grand au plus petit) | Tous

