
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
- Le partenaire est créé et apparaît dans la liste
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
| URL Esabora | champ texte | N | O | O | O
| Token Esabora | champ texte | N | O | O | O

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
Les compétences disponibles sont les suivantes : 
 - Accompagnement juridique 
 - Accompagnement social 
 - Accompagnement travaux
 - Arrêtés 
 - Conciliation 
 - Consignation AL 
 - DALO 
 - Diogène 
 - FSL 
 - Hébergement / relogement 
 - Insalubrité 
 - Mise en sécurité / Péril 
 - Non décence 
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
1. Accéder à la fiche partenaire
2. Cliquer sur le bouton d'édition
3. Accéder au formulaire d'édition
4. Modifier les champs voulus
6. Cliquer sur "Enregistrer"

Conséquences :
- Retour à la fiche partenaire avec success message "Le partenaire a bien été modifié."
- Le partenaire est modifié

-----

## Gérer les utilisateurs d'un partenaire
### Ajouter un utilisateur
Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle admin partenaire ou supérieur

Accès par rôle : 
- L'admin partenaire : menu > outil admin > Mon partenaire
- Le responsable territoire & SA : Menu > Outil admin > Partenaires > Bouton "voir le partenaire"

User flow :
1. Accéder à la fiche partenaire
2. Cliquer sur le bouton "Ajouter un utilisateur"
3. Accéder au formulaire
4. Remplir les champs -> vérification sur l'adresse email
6. Cliquer sur "Enregistrer"

Conséquences :
- Retour à la fiche partenaire avec success message "L'utilisateur a bien été créé. Un email de confirmation a été envoyé à {{email}}"
- L'utilisateur est créé et visible dans la liste des users du partenaire (sur la fiche partenaire)
- Un email d'activation est envoyé au user

### Editer un utilisateur
Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle admin partenaire ou supérieur

Accès par rôle : 
- L'admin partenaire : menu > outil admin > Mon partenaire
- Le responsable territoire & SA : Menu > Outil admin > Partenaires > Bouton "voir le partenaire"

User flow :
1. Accéder à la fiche partenaire
2. Cliquer sur le bouton "Edition" du user
3. Accéder au formulaire
4. Modifier les champs concernés
6. Cliquer sur "Enregistrer"

Conséquences :
- Retour à la fiche partenaire avec success message "L'utilisateur a bien été modifié."
- L'utilisateur est modifié et visible dans la liste des users du partenaire (sur la fiche partenaire)
- Si modification de l'adresse email : un email d'activation est envoyé au user

-----

## Supprimer un partenaire
Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle admin responsable territoire ou supérieur

Accès : Menu > Outil admin > Partenaires

User flow :
1. Accéder à la liste des partenaires
2. Cliquer sur le bouton de suppression
3. Accéder à la modale de confirmation
4. Cliquer sur "Valider"

Conséquences :
- Retour au listing partenaire avec le success message "Le partenaire a bien été supprimé."
- Les comptes utilisateurs du partenaire sont supprimés
- Des emails de suppression sont envoyés aux users du partenaire
- Affectations acceptées sur signalement en cours : 
    - le partenaire est désaffecté 
    - On ajoute une mention "partenaire supprimé" sur les suivis qu'il a renseignés dans le signalement
- Les affectations en attente sont supprimées

**Modale de confirmation**     
*Titre* : Suppression du partenaire {{nom partenaire}}
*Texte* :      
Vous êtes sur le point de supprimer le partenaire.
Une fois le partenaire supprimé : 
- Le partenaire sera retiré des signalements en cours
- Les affectations en attente du partenaire seront supprimées
- Tous les comptes utilisateurs du partenaires seront supprimés.
Voulez-vous vraiment supprimer le partenaire ?

*Boutons* : 
- A droite : Oui, supprimer
- A gauche : Non, annuler