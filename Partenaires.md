# Gestion des partenaires

Accès rapide : 
- [Liste des partenaires](https://github.com/MTES-MCT/histologe/wiki/Partenaires#liste-des-partenaires)
- [Créer un partenaire](https://github.com/MTES-MCT/histologe/wiki/Partenaires#cr%C3%A9er-un-partenaire)
- [Editer un partenaire](https://github.com/MTES-MCT/histologe/wiki/Partenaires#editer-un-partenaire)
- [Gérer les utilisateurs d'un partenaire](https://github.com/MTES-MCT/histologe/wiki/Partenaires#g%C3%A9rer-les-utilisateurs-dun-partenaire)
- [Supprimer un partenaire](https://github.com/MTES-MCT/histologe/wiki/Partenaires#supprimer-un-partenaire)

## Liste des partenaires
Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle Responsable de territoire ou supérieur

La liste des partenaires est accessible depuis le BO (/bo/partenaires) via le menu **Outils admin > Partenaires**.
Elle reprend la liste des partenaires : 
- Pour les responsables territoire : tous les partenaires de son territoire
- Pour les super admin : tous les partenaires de tous les territoires

### Filtres
| Champ| Type de champ | Resp. territoire | Super Admin | 
| :--- | :---- | :---: | :---:
| Nom | Recherche libre sur le nom du partenaire | Oui | Oui
| Territoire | Dropdown liste des territoires classés par numéro de département -> sélection unique | Non | Oui
| Type | Dropdown liste des types par ordre alphabétique -> sélection unique | Oui | Oui
| Compétences | Dropdown liste compétences par ordre alphabétique -> sélection unique | Oui | Oui

### Tableau / infos
| Colonne | Desc. | Tri | Resp. territoire | Super Admin
| :--- | :---- | :---- | :---: | :---:
| ID | ID du partenaire | Oui ordre de grandeur | Oui | Oui
| Dpt. | Numéro du département | Oui ordre de grandeur | Non | Oui
| Partenaire | Nom du partenaire -> Sur 2 lignes max sinon on tronque et ajoute "..." | Par défaut : ordre alphabétique | Oui | Oui
| Type | Type de partenaire | Oui ordre alpha | Oui | Oui
| Compétences | Tags compétences -> en mettre sur 2 lignes max puis un "+N" (nombre restant) | Non | Oui | Oui
| INSEE | labels codes INSEE -> en mettre sur 2 lignes max puis un "+N" (nombre restant) | Non | Oui | Oui
| Actions | 3 boutons d'action | Non | Oui | Oui

### Actions disponibles
Dans le header de la page : 
- Créer un partenaire

Dans le tableau
- Editer le partenaire
- Gérer les utilisateurs
- Supprimer le partenaire

## Créer un partenaire

Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle Responsable de territoire ou supérieur

User flow
1. Accéder à la liste des partenaires
2. Cliquer sur le bouton "Ajouter un partenaire"
3. Accéder au formulaire de création
4. Saisir le nom et type de partenaire
5. Remplir les champs supplémentaires (en fonction du type)
6. Cliquer sur "Enregistrer"

Conséquences
- Retour à la liste des partenaires avec success message "Le partenaire a bien été créé."
- Le partenaire et créé et apparaît dans la liste
- Le partenaire peut être affecté aux signalements du territoire en prenant en compte des codes INSEE sur les partenaires concernés


### Types de partenaires
Plusieurs types de partenaires sont disponibles.
En fonction du type de partenaire sélectionné, différents champs vont être affichés dans le formulaire.

| Type | Champ INSEE | Champs ESABORA
| :--- | :---: | :---:
| ADIL | N | N
| ARS | N | N
| Association | N | N
| Bailleur social | N | N
| CAF / MSA | N | N
| CCAS | O | N
| Commune / SCHS | O | O
| Conciliateurs | N | N
| Conseil départemental | N | N
| DDETS | N | N
| DDT/M | N | N
| Dispositif rénovation habitat | N | N
| EPCI | O | N
| Opérateur visites et travaux | N | N
| Police / Gendarmerie | N | N
| Préfecture | N | N
| Tribunal | N | N
| Autre | N | N

### Compétences

## Editer un partenaire

## Gérer les utilisateurs d'un partenaire

## Supprimer un partenaire