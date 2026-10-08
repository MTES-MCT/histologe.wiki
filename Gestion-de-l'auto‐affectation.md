# Gestion de l'auto-affectation

## Sommaire

 1. [Introduction](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#introduction) 
	 - [Explication des paramètres possibles](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#explication-des-paramètres-possibles-) 
 2. [Activer l'auto-affectation pour un territoire](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#activer-lauto-affectation-pour-un-territoire)
	 - [Liste des règles d'auto-affectation](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#liste-des-règles-dauto-affectation) 
	 - [Ajouter une règle d'auto-affectation](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#ajouter-une-règle-dauto-affectation)
	 - [Importer des règles d'auto-affectation](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#importer-des-r%C3%A8gles-dauto-affectation)
	 - [Editer une règle d'auto-affectation](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#editer-une-règle-dauto-affectation)
	 - [Supprimer une règle d'auto-affectation](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#supprimer-une-règle-dauto-affectation)
3. [Savoir si un partenaire est concerné par une règle d'auto-affectation](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#savoir-si-un-partenaire-est-concerné-par-une-règle-dauto-affectation)


## Introduction
L'auto-affectation est maintenant activable pour n'importe quel territoire de façon modulable. 
Fonctionnalité paramétrable et activable uniquement par les Super-Admin

Pour chaque territoire, on peut avoir de 0 à x règles d'auto-affectation.
Le principe de base de l'auto-affectation est d'affecter par type de partenaire.

Quand un signalement est créé, on va parcourir les règles existantes et actives pour le territoire concerné. 
Pour chaque règle, on va faire le tour des partenaires du territoire et vérifier si la règle est satisfaite à la fois par le partenaire ( type de partenaire, code insee du partenaire, id) et du signalement (code insee du signalement, profil déclarant du signalement, parc du logement du signalement, situation allocataire du signalement)...
Si la règle est satisfaite, alors le partenaire est automatiquement affecté au signalement. (et s'il y a de l'interconnexion alors ce qui doit être fait est fait)
Si au moins une règle est satisfaite, alors le signalement est validé et un suivi est créé.

Exemples de règle : 

![image](https://github.com/user-attachments/assets/cdc2a24e-a515-424b-99eb-4201282b6d5f)

Dans cet exemple (exemple pas réel), si un signalement est créé dans l'Hérault : 
- s'il est dans le parc public alors aucun partenaire n'est affecté
- s'il est dans le parc privé, un partenaire de type Commune / SCHS ayant le même code insee que le signalement sera affecté s'il existe
- toujours dans le parc privé, si le signalement a été fait par un allocataire CAF, alors un partenaire de type CAF / MSA sera affecté s'il existe
- toujours dans le parc privé, si le signalement a un code insee 34033, 34048 ou 34145, alors un partenaire de type Conseil Départemental sera affecté s'il existe
- toujours dans le parc privé, et si le signalement a été créé par le locataire, alors un EPCI ayant le code insee du signalement sera affecté s'il existe

--> si au moins un partenaire a été affecté, alors le signalement est validé et un suivi est créé.


### Explication des paramètres possibles : 
Ces premiers champs sont présentés sous forme de liste avec les valeurs possibles : 
- **Type de partenaire** : il est obligatoire de choisir un type de partenaire existant dans la liste. Il est possible de créer plusieurs règles pour un même type de partenaire, mais il faut vérifier qu'elles ne sont pas en conflit l'une avec l'autre, car ce n'est pas fait automatiquement
-  **Profil de déclarant** : on peut choisir un des 6 profils (`locataire`, `bailleur_occupant`, `bailleur`, `tiers_pro`, `tiers_particulier`, `service_secours`) ou `all` (tous les profils), ou `tiers` ( = bailleur + tiers_pro + tiers_particulier + service_secours) ou `occupant` ( = locataire + bailleur_occupant)
- **Parc de logements concerné** : on peut choisir `all` (tous les logements), `prive` (logements du parc privé), `public` (logements du parc public), `non_renseigne` (logements dont le parc n'est pas renseigné)
- **Allocataire** : on peut choisir `all` (tous les foyers), `oui` (tous les foyers allocataires), `non` (tous les foyers non-allocataires), `caf` (tous les foyers allocataires de la caf), `msa` (tous les foyers allocataires de la msa)
- **Accompagnement par un travailleur social** : on peut choisir `all`, `oui`, `non`, `nsp` (ne sait pas)
- **Demande de logement social** : on peut choisir `all``, `oui`, `non`, `nsp` (ne sait pas)
Les 6 derniers champs sont des champs facultatifs, mais voici ce qu'il faut y inscrire : 
- **Code insee à inclure** : ce champ permet de matcher le code insee du signalement avec une éventuelle restriction sur les codes insee. Si on met `all`, alors tous les signalements pourront être concernés (sous réserve que les autres paramètres soient ok), si on met `partner_list` alors on restreint pour n'affecter le partenaire que si le signalement a un code insee que le partenaire a aussi, enfin on peut restreindre sur quelques codes insee qu'on renseigne séparés par des virgules
- **Code insee à exclure** : ce champ est facultatif. Il permet une grande modularité car on peut y rentrer une liste de codes insee séparés par des virgules, et les signalements situés sur les communes de ces codes insee **ne seront pas concernés** par cette règle d'auto-affectation.
- **IDs partenaire à exclure** : ce champ est facultatif. Il permet une grande modularité car on peut y rentrer une liste d'id de partenaire séparés par des virgules, et les partenaires concernés **ne seront pas affectés automatiquement**.
- **Procédures suspectées** : on peut y choisir une ou plusieurs procédures suspectées pour restreindre les affectations (utile par exemple pour les partenaires de type ARS, on peut se contenter de la procédure Insalubrité) 
- **IDs zone à inclure** : ce champ est facultatif. Il permet une grande modularité car on peut y rentrer une liste d'id de zone séparés par des virgules, et seuls les signalements situés dans ces zones seront affectés si le reste des règles est valide.
- **IDs zone à exclure** : ce champ est facultatif. Il permet une grande modularité car on peut y rentrer une liste d'id de zone séparés par des virgules, et seuls les signalements NON-situés dans ces zones seront affectés si le reste des règles est valide.

# Activer l'auto-affectation pour un territoire

## Liste des règles d'auto-affectation

### Prérequis
- Avoir un compte actif sur la plateforme
- Avoir le rôle Super Admin

### Accès 
La liste des règles d'auto-affectation est accessible depuis le BO (/bo/auto-affectation/) via le menu **Outils admin > Règles d'auto-affectation**. Elle reprend la liste des règles d'auto-affectation :
- Pour le Super Admin toutes les règles de tous les territoires

### Header et filtre
L'en-tête de la page contient : 
- Le titre de page
- Un bouton d'ajout de règle : ouvre la page de création 
- Des filtres : 
	- Un filtre liste déroulante sur le territoire, dispo pour le SA uniquement

### Tableau / info
|Champ|Type de champ | Valeurs possibles |
|:--|:--|:--|
| Territoire | Numéro de département et nom du territoire | --  | 
| Statut | Statut de la règle | ACTIVE ou ARCHIVED  | 
| Type de partenaire | Type du partenaire concerné | toutes les valeurs possibles pour les type de partenaire | 
| Profil déclarant | Profil déclarant concerné |  un des 6 profils existants ou `all` ou `tiers` ou `occupant`  | 
| Parc |Le parc de logement concerné |  `all` ou `prive` ou `public` ou `non_renseigne`  | 
| Allocataire | Le type de foyer concerné |  `all` ou `non` ou `oui` ou `caf` ou `msa`| 
| Code insee inclus | La localisation des logements concernés |  `all` ou `partner_list` ou  une  liste de codes insee séparés par des virgules| 
| Code insee exclus | La localisation des logements concernés |  rien ou  une  liste de codes insee séparés par des virgules| 
| Id partenaires exclus | L'id des partenaires pour lesquels le signalement ne sera pas affectés |  rien ou  une  liste d'id séparés par des virgules| 

#### Actions du tableau
Sur chaque ligne, 2 actions sont disponibles : 
- Editer la règle : ouvre la page d'édition
- Supprimer la règle : ouvre la modale de suppression

![image](https://github.com/user-attachments/assets/bf442530-517d-492d-b46b-511fb0e30ef8)


## Ajouter une règle d'auto-affectation

### User flow
 1. Accéder à la liste des règles d'auto-affectation
 2. Cliquer sur le bouton `Ajouter une règle d'auto-affectation`
 3. Accéder à la page avec le formulaire de création
 4. Remplir le formulaire
 5. Cliquer sur valider

![image](https://github.com/user-attachments/assets/99548403-0f82-42bd-8815-6883c5e0d289)

#### Conséquences
Une vérification est faite sur toutes les valeurs saisies. 
Si il y a un souci : 
- On a des messages d'erreur
- La règle n'est pas créée

Sinon :
- Retour sur la liste des règles avec un message de succès `La règle a bien été créée.`
- La règle est créée et est visible dans la liste

## Importer des règles d'auto-affectation

### User flow
 1. Accéder à la liste des règles d'auto-affectation
 2. Cliquer sur le bouton `Importer des règles d'auto-affectation`
 3. Accéder à la page avec le formulaire d'import
 4. Sélectionner le territoire, et choisir le csv
 5. Cliquer sur "Importer les règles"
<img width="1067" height="893" alt="image" src="https://github.com/user-attachments/assets/d6624ffb-08fe-4175-92e4-0f00ebb85cce" />


#### Conséquences
Une vérification est faite sur toutes les lignes du csv. 
Si il y a un souci : 
- On a des messages d'erreur
- Les règles ne sont pas importées

Sinon :
- Retour sur la liste des règles avec un message de succès `x règle(s) créée(s) sur le territoire XXX. y règle(s) existante(s) archivée(s).`
- Les anciennes règles du territoire sont archivées
- Les nouvelles règles du csv sont créées et visibles dans la liste

## Editer une règle d'auto-affectation

### User flow
 1. Accéder à la liste des règles d'auto-affectation
 2. Cliquer sur le bouton d'édition dans le tableau
 3. Accéder à la page avec le formulaire de création
 4. Remplir le formulaire
 5. Cliquer sur valider
![image](https://github.com/user-attachments/assets/926d1f6d-5dcd-4685-ab7a-c5b2b94886b1)


#### Conséquences
Une vérification est faite sur toutes les valeurs saisies. 
Si il y a un souci : 
- On a des messages d'erreur
- La règle n'est pas modifiée

Sinon :
- Retour sur la liste des règles avec un message de succès `La règle a bien été modifiée.`
- La règle est modifiée et est visible dans la liste

## Supprimer une règle d'auto-affectation

### User flow
 1. Accéder à la liste des règles
 2. Cliquer sur le bouton de suppression dans le tableau
 3. Accéder à la modale de suppression
 5. Cliquer sur le bouton `Oui, supprimer`

![image](https://github.com/user-attachments/assets/4e0c46ba-1d3c-4514-8dd1-9bd890311ff5)


#### Conséquences
- Retour sur la liste des règles avec un message de succès `La règle a bien été archivée.`
- La règle est archivée
- Elle n'est plus prise en compte lors de la création d'un signalement
- Elle n'apparait plus dans la fiche du partenaire

----

# Savoir si un partenaire est concerné par une règle d'auto-affectation

### Prérequis
- Avoir un compte actif sur la plateforme
- Avoir le rôle Super Admin

### Accès 
Sur une page partenaire, on peut savoir si un partenaire est concerné par une ou plusieurs règles d'auto-affection : 
![image](https://github.com/user-attachments/assets/f50c1f19-4a73-4c73-a3c1-c18ced009780)

S'il y en a plusieurs, on a la liste, ce qui permet de savoir si on a des contradictions entre les règles : 
![image](https://github.com/user-attachments/assets/8c0712ce-5339-4c06-9ad9-b1b1ea877b6a)

A noter qu'une règle archivée n'apparait pas dans cette page !

Si aucune règle d'auto-affectation ne concerne ce partenaire, alors rien n'apparait dans la pagee partenaire : 
![image](https://github.com/user-attachments/assets/66386426-0ac5-416c-89ef-01ea2994a75b)
