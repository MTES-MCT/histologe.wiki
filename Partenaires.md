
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
- Voir le partenaire
- Gérer les utilisateurs
- Supprimer le partenaire

## Créer un partenaire

Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle Responsable de territoire ou supérieur

User flow :
1. Accéder à la liste des partenaires
2. Cliquer sur le bouton "Ajouter un partenaire"
3. Accéder au formulaire de création
4. Saisir le nom et type de partenaire
5. Remplir les champs supplémentaires (en fonction du type)
6. Cliquer sur "Enregistrer"

Conséquences :
- Retour à la liste des partenaires avec success message "Le partenaire a bien été créé."
- Le partenaire et créé et apparaît dans la liste
- Le partenaire peut être affecté aux signalements du territoire en prenant en compte des codes INSEE sur les partenaires concernés

### Champs disponibles
Les champs à remplir dans le formulaire de création dépendent du type de partenaire (voir partie dédiée).
| Champ | Type de champ | Obligatoire | Dépend du type | Resp. territoire | SA
| :--- | :--- | :---: | :---: | :---: | :---:
| Territoire | Dropdown liste territoires | O | N | N | O
| Nom du partenaire | champ texte | O | N | O | O
| Email générique | champ texte avec vérif format email | O | N | O | O
| Type | dropdown liste types | O | N | O | O
| Compétences | autocomplete sélection multiple | O | N | O | O
| Codes INSEE | champ texte | O | O | O | O
| Zone permis de louer* | champ texte | N | O | O | O
| URL Esabora | champ texte | O | O | O | O
| Token Esabora | champ texte | O | O | O | O

*Pour la zone permis de louer : on renseigne les codes INSEE concernés.

### Types de partenaires
Plusieurs [types de partenaires](https://docs.google.com/spreadsheets/d/1j5AjRJ0Oa4ib4VjjbOB10R_aDyvuLILnECFVx-Kp9w0/edit#gid=0) sont disponibles.
En fonction du type de partenaire sélectionné, différents champs vont être affichés dans le formulaire.

| Type | Champ INSEE | Champs ESABORA | Champ zone permis de louer
| :--- | :---: | :---: | :---:
| ADIL | N | N | N
| ARS | N | N | N
| Association | N | N | N
| Bailleur social | N | N | N
| CAF / MSA | N | N | N
| CCAS | O | N | N
| Commune / SCHS | O | O | O
| Conciliateurs | N | N | N
| Conseil départemental | N | N | N
| DDETS | N | N | N
| DDT/M | N | N | N
| Dispositif rénovation habitat | N | N | N
| EPCI | O | N | O
| Opérateur visites et travaux | N | N | N
| Police / Gendarmerie | N | N | N
| Préfecture | N | N | N
| Tribunal | N | N | N
| Autre | N | N | N

### Compétences
Les compétences vont permettre d'automatiser certaines actions sur le BO ou d'afficher des informations différentes.     
Un partenaire peut avoir plusieurs compétences.     
Les compétences disponibles sont les suivantes (A valider): 
 - Accompagnement juridique
 - Accompagnement social
 - Accompagnement travaux
 - Allocataires 
 - Arrêtés 
 - Conciliation 
 - Consignation AL 
 - DALO 
 - Diogène / Incurie 
 - FSL 
 - Hébergement / relogement 
 - Insalubrité 
 - Mise en sécurité / Péril 
 - Non décence énergétique 
 - Nuisibles 
 - RSD 
 - Visites

-----

## Editer un partenaire

Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle admin partenaire ou supérieur

Accès par rôle : 
- L'admin partenaire : menu > outil admin > Mon partenaire
- Le responsable territoire & SA : Menu > Outil admin > Partenaires > Bouton "voir le partenaire"

User flow :
1. Accéder à la liste des partenaires
2. Cliquer sur le bouton "Ajouter un partenaire"
3. Accéder au formulaire de création
4. Saisir le nom et type de partenaire
5. Remplir les champs supplémentaires (en fonction du type)
6. Cliquer sur "Enregistrer"

Conséquences :
- Retour à la liste des partenaires avec success message "Le partenaire a bien été créé."
- Le partenaire et créé et apparaît dans la liste
- Le partenaire peut être affecté aux signalements du territoire en prenant en compte des codes INSEE sur les partenaires concernés

## Gérer les utilisateurs d'un partenaire

## Supprimer un partenaire