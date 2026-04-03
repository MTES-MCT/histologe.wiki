
# Gestion des partenaires

Accès rapide : 
- [Liste des partenaires](https://github.com/MTES-MCT/histologe/wiki/Partenaires#liste-des-partenaires)
- [Créer un partenaire](https://github.com/MTES-MCT/histologe/wiki/Partenaires#cr%C3%A9er-un-partenaire)
- [Editer un partenaire](https://github.com/MTES-MCT/histologe/wiki/Partenaires#editer-un-partenaire)
- [Gérer les utilisateurs d'un partenaire](https://github.com/MTES-MCT/histologe/wiki/Partenaires#g%C3%A9rer-les-utilisateurs-dun-partenaire)
- [Supprimer un partenaire](https://github.com/MTES-MCT/histologe/wiki/Partenaires#supprimer-un-partenaire)
- [Périmètre d'intervention du partenaire](https://github.com/MTES-MCT/histologe/wiki/Partenaires#permimetre-dintervention)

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

![image](https://user-images.githubusercontent.com/97226289/220194717-b1dcf8e1-090c-4deb-9443-6861a26eeb4e.png)

### Tableau / infos
| Colonne | Desc. | Tri | Resp. territoire | Super Admin
| :--- | :---- | :---- | :---: | :---:
| ID | ID du partenaire | Oui ordre de grandeur | Oui | Oui
| Dpt. | Numéro du département | Oui ordre de grandeur | Non | Oui
| Partenaire | Nom du partenaire -> Sur 2 lignes max sinon on tronque et ajoute "..." | Par défaut : ordre alphabétique | Oui | Oui
| Type | Type de partenaire | Oui ordre alpha | Oui | Oui
| Compétences | Pastille avec le nb de compétences renseignées | Non | Oui | Oui
| INSEE | labels codes INSEE -> en mettre sur 2 lignes max puis un "+N" (nombre restant) | Non | Oui | Oui
| Actions | 2 boutons d'action | Non | Oui | Oui

![image](https://user-images.githubusercontent.com/97226289/220194792-10f38d3c-8794-4348-a080-ac4b63ea6e7a.png)

### Actions disponibles
Dans le header de la page : 
- Créer un partenaire

Dans le tableau
- Voir le partenaire
- Supprimer le partenaire

## Créer un partenaire
![image](https://user-images.githubusercontent.com/97226289/220194842-4656b4c4-1156-4010-95e0-1cafc42aa770.png)

Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle Responsable de territoire ou supérieur

[User flow](https://xd.adobe.com/view/6078cc0b-9cbe-4039-b94d-ba77d50c97f8-352b/) :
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
| Compétences | autocomplete sélection multiple | N | N | O | O
| Codes INSEE* | champ texte | N | N | O | O
| Zone permis de louer** | champ texte | N | O | O | O
| URL Esabora | champ texte | N | O | O | O
| Token Esabora | champ texte | N | O | O | O

*Pour les codes INSEE : si aucun code renseigné, on considère qu'il est compétent pour le territoire complet.     
**Pour la zone permis de louer : on renseigne les codes INSEE concernés.

### Types de partenaires
Plusieurs [types de partenaires](https://docs.google.com/spreadsheets/d/1j5AjRJ0Oa4ib4VjjbOB10R_aDyvuLILnECFVx-Kp9w0/edit#gid=0) sont disponibles.
- En fonction du type de partenaire sélectionné, différents champs vont être affichés dans le formulaire.
- En fonction du type de partenaire sélectionné, des compétences peuvent être préselectionnées en fonction de la configuration disponible dans le fichier [competence.yml](https://github.com/MTES-MCT/histologe/blob/main/config/app/competences.yaml)

| Type | Champ INSEE | Champs ESABORA | Champ zone permis de louer
| :--- | :---: | :---: | :---:
| ADIL | O | N | N
| ARS | O | N | N
| Association | O | N | N
| Bailleur social | O | N | N
| CAF / MSA | O | N | N
| CCAS | O | N | N
| Commune / SCHS | O | O | O
| Conciliateurs | O | N | N
| Conseil départemental | O | N | N
| DDETS | O | N | N
| DDT/M | O | N | N
| Dispositif rénovation habitat | O | N | N
| EPCI | O | N | O
| Opérateur visites et travaux | O | N | N
| Police / Gendarmerie | O | N | N
| Préfecture / Sous-préfecture | O | N | N
| Tribunal | O | N | N
| Autre | O | N | N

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
![image](https://user-images.githubusercontent.com/97226289/220195123-6a8ae26f-7241-4566-9d83-e76bce7ebb2c.png)

Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle admin partenaire ou supérieur

Accès par rôle : 
- L'admin partenaire : menu > outil admin > Mon partenaire
- Le responsable territoire & SA : Menu > Outil admin > Partenaires > Bouton "voir le partenaire"

[User flow](https://xd.adobe.com/view/6078cc0b-9cbe-4039-b94d-ba77d50c97f8-352b/screen/68772178-9ecc-4fd0-83ca-e9a25637e47c/) :
1. Accéder à la fiche partenaire
2. Cliquer sur le bouton d'édition
3. Accéder au formulaire d'édition
4. Modifier les champs voulus
6. Cliquer sur "Enregistrer"

Conséquences :
- Retour à la fiche partenaire avec success message "Le partenaire a bien été modifié."
- Le partenaire est modifié

### Modifier le territoire d'un partenaire
En tant que Super Admin, je peux modifier le territoire d'un partenaire. Cela équivaut à "transférer" le partenaire et ses users d'un territoire à un autre.     
Dans ce cas, d'autres conséquences sont à prévoir : 
- Des emails de transfert sont envoyés aux users du partenaire
- Affectations acceptées sur signalement en cours :
    - le partenaire est désaffecté
    - On ajoute une mention "partenaire supprimé" sur les suivis qu'il a renseignés dans le signalement
- Les affectations en attente sont supprimées
- Si partenaire a la compétence "visite"
    - Les visites planifiées sont annulées
    - Les visites terminées (la date planifiée est dépassée) sans conclusion : on retire le partenaire de la visite pour que le responsable territoire ou un autre partenaire avec la compétence visite puisse compléter la conclusion -> On envoie la notif et l'email "conclusion à renseigner" aux responsables de territoire et aux partenaires affectés au signalement (affectation acceptée ou en attente) ayant la compétence visite.

-----

## Gérer les utilisateurs d'un partenaire
### Ajouter un utilisateur
![image](https://user-images.githubusercontent.com/97226289/220195176-0b4698e8-1bd8-4b82-8b2c-19cd9b4653c1.png)

Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle admin partenaire ou supérieur

Accès par rôle : 
- L'admin partenaire : menu > outil admin > Mon partenaire
- Le responsable territoire & SA : Menu > Outil admin > Partenaires > Bouton "voir le partenaire"

[User flow](https://xd.adobe.com/view/6078cc0b-9cbe-4039-b94d-ba77d50c97f8-352b/screen/b79a45d9-4567-4b5c-861d-0446217ad5c9/) :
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
![image](https://user-images.githubusercontent.com/97226289/220195295-b044fbf2-48b0-4f01-a452-c365d95e1b0f.png)

Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle admin partenaire ou supérieur

Accès par rôle : 
- L'admin partenaire : menu > outil admin > Mon partenaire
- Le responsable territoire & SA : Menu > Outil admin > Partenaires > Bouton "voir le partenaire"

[User flow](https://xd.adobe.com/view/6078cc0b-9cbe-4039-b94d-ba77d50c97f8-352b/screen/5a3e987e-ae90-459d-b5c1-5eadfa313795) :
1. Accéder à la fiche partenaire
2. Cliquer sur le bouton "Edition" du user
3. Accéder au formulaire
4. Modifier les champs concernés
5. Cliquer sur "Enregistrer"

Conséquences :
- Retour à la fiche partenaire avec success message "L'utilisateur a bien été modifié."
- L'utilisateur est modifié et visible dans la liste des users du partenaire (sur la fiche partenaire)
- Si modification de l'adresse email : un email d'activation est envoyé au user

### Transférer un utilisateur (existant)
Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle responsable territoire ou supérieur

Accès par rôle : Menu > Outil admin > Partenaires > Bouton "voir le partenaire"

User flow:
1. Accéder à la fiche partenaire
2. Cliquer sur le bouton "Transfert" du user
3. Accéder à la modale
4. Sélectionner un partenaire
5. Cliquer sur "Enregistrer"

Conséquences :
- Retour à la fiche partenaire avec success message "L'utilisateur a bien été transféré."
- L'utilisateur est modifié, il apparaît dans le nouveau partenaire et plus dans l'ancien
- Un email de transfert est envoyé au user

### Supprimer un utilisateur (existant)
Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle responsable territoire ou supérieur

Accès par rôle : Menu > Outil admin > Partenaires > Bouton "voir le partenaire"

User flow:
1. Accéder à la fiche partenaire
2. Cliquer sur le bouton "Suppression" du user
3. Accéder à la modale de confirmation
4. Cliquer sur "Oui, supprimer"

Conséquences :
- Retour à la fiche partenaire avec success message "L'utilisateur a bien été supprimé."
- Le compte user est archivé, il apparaît pour le super admin dans la liste des comptes archivés
- Un email est envoyé au user pour l'informer de la suppression de son compte

-----

## Supprimer un partenaire
![image](https://user-images.githubusercontent.com/97226289/220195990-596a93c8-5fb7-4b87-84e0-1da2d65d095a.png)

Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle admin responsable territoire ou supérieur

Accès : Menu > Outil admin > Partenaires

[User flow](https://xd.adobe.com/view/6078cc0b-9cbe-4039-b94d-ba77d50c97f8-352b/screen/cea71ec1-13e3-41d1-a8d9-290d85ff2bda) :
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
- Si partenaire a la compétence "visite"
    - Les visites planifiées sont annulées
    - Les visites terminées (la date planifiée est dépassée) sans conclusion : on retire le partenaire de la visite pour que le responsable territoire ou un autre partenaire avec la compétence visite puisse compléter la conclusion -> On envoie la notif et l'email "conclusion à renseigner" aux responsables de territoire et aux partenaires affectés au signalement (affectation acceptée ou en attente) ayant la compétence visite.

**Modale de confirmation**     
*Titre* : Suppression du partenaire {{nom partenaire}}
*Texte* :      
Vous êtes sur le point de supprimer le partenaire.
Une fois le partenaire supprimé : 
- Le partenaire sera retiré des signalements en cours
- Les affectations en attente du partenaire seront supprimées
- Tous les comptes utilisateurs du partenaires seront supprimés.
- Les visites planifiées par le partenaire seront annulées.

Voulez-vous vraiment supprimer le partenaire ?

*Boutons* : 
- A droite : Oui, supprimer
- A gauche : Non, annuler

-----

## Périmètre d'intervention du partenaire
<img width="1361" height="693" alt="Screenshot 2026-04-03 at 14-37-09 Partenaire - Signal-Logement" src="https://github.com/user-attachments/assets/92adffc6-2bdf-4ff7-be1d-428dd9acbbee" />

Il est possible de restreindre le périmètre d'intervention d'un partenaire selon des communes,EPCI, et zones.
- Le champs commune permet de limiter le périmètre sur une ou plusieurs commune 
- Le champs EPCI permet de limiter le périmètre sur un ou plusieurs EPCI (ce champ n'est pas disponible pour les partenaire de type commune)
Ces deux champs filtre sur le code insee enregistré sur les signalements

- Les champs Zones et Zones a exclure permettent de restreindre le périmètre en fonction de zone géographique.
Le filtre se fait sur le champ géolocalisation des signalements.

Si plusieurs des champs Commune, EPCI ou Zones sont renseigné, il suffit qu'une des valeur correspondent pour que le signalement soit considéré dans le périmètre.
Exemple j'ai une commune Montpellier et une Zone hors de Montpellier, j'aurais accès a tous le signalements de Montpellier et ceux de la zone hors de Montpellier.









