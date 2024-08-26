# Gestion de l'auto-affectation

## Sommaire

 1. [Introduction](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#introduction) 
	 - [Explication des paramètres possibles](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#explication-des-paramètres-possibles-) 
 2. [Activer l'auto-affectation pour un territoire](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#activer-lauto-affectation-pour-un-territoire)
	 - [Liste des règles d'auto-affectation](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#liste-des-règles-dauto-affectation) 
	 - [Ajouter une règle d'auto-affectation](/MTES-MCT/histologe/wiki/Gestion-de-l'auto‐affectation#ajouter-une-règle-dauto-affectation)
	 - [Editer une règle d'auto-affectation](/MTES-MCT/histologe/wiki/Gestion-des-etiquettes#editer-une-étiquette)
	 - [Supprimer une règle d'auto-affectation](/MTES-MCT/histologe/wiki/Gestion-des-etiquettes#supprimer-une-étiquette)
3. [Gérer les étiquettes d'un signalement](/MTES-MCT/histologe/wiki/Gestion-des-etiquettes#gérer-les-étiquettes-dun-signalement)
	- [Attribuer des étiquettes à un signalement](/MTES-MCT/histologe/wiki/Gestion-des-etiquettes#attribuer-des-étiquettes-à-un-signalement)
	- [Retirer des étiquettes à un signalement](/MTES-MCT/histologe/wiki/Gestion-des-etiquettes#retirer-des-étiquettes-à-un-signalement)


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
Les 3 derniers champs sont des champs libres, mais voici ce qu'il faut y inscrire : 
- **Code insee à inclure** : ce champ permet de matcher le code insee du signalement avec une éventuelle restriction sur les codes insee. Si on met `all`, alors tous les signalements pourront être concernés (sous réserve que les autres paramètres soient ok), si on met `partner_list` alors on restreint pour n'affecter le partenaire que si le signalement a un code insee que le partenaire a aussi, enfin on peut restreindre sur quelques codes insee qu'on renseigne séparés par des virgules
- **Code insee à exclure** : ce champ est facultatif. Il permet une grande modularité car on peut y rentrer une liste de codes insee séparés par des virgules, et les signalements situés sur les communes de ces codes insee **ne seront pas concernés** par cette règle d'auto-affectation.
- **IDs partenaire à exclure** : ce champ est facultatif. Il permet une grande modularité car on peut y rentrer une liste d'id de partenaire séparés par des virgules, et les partenaires concernés **ne seront pas affectés automatiquement**.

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
- Retour sur la liste des étiquettes avec un message de succès `L'étiquette a bien été créée.`
- L'étiquette est créée et est visible dans la liste : on passe le nom saisi en uppercase
- L'étiquette peut être attribuée aux signalements du territoire, 
- L'étiquette est disponible dans les filtres de la liste signalements et de statistiques

## Editer une étiquette
Le [prototype est dispo](https://xd.adobe.com/view/c7ed3944-7189-49c4-a6a3-f9b8ee6f7c28-92be/screen/56899806-3c05-4496-9b3d-1617cddeca61/) en ligne.

### User flow
 1. Accéder à la liste des étiquettes
 2. Cliquer sur le bouton d'édition dans le tableau
 3. Accéder à la modale avec le formulaire de création
	 -  Titre de la modale : `Modifier l'étiquette : {{name}}` pour le SA, le titre est : `{{Num dpt}} {{nom territoire}} - Modifier l'étiquette : {{name}}`
	 - Texte : `L'étiquette sera mise à jour sur tous les signalements dans lesquelles elle est utilisée, et dans les filtres sur la liste de signalements.`
	 - Champ de saisie `Etiquette` avec l'étiquette actuelle
 4. Remplir le formulaire
 5. Cliquer sur valider

![image](https://github.com/user-attachments/assets/a599de1e-ffd2-49e7-ad47-e583757d6d35)

#### Conséquences
Une vérification est faite sur le nom saisi. 
Si l'étiquette existe déjà pour le territoire (nom correspondant strictement, peu importe la casse) : 
- On reste sur la modale et on affiche un message d'erreur sous le champ `Ce nom d'étiquette est déjà utilisé. Veuillez saisir une autre nom.`
- L'étiquette n'est pas modifiée

Sinon :
- Retour sur la liste des étiquettes avec un message de succès `L'étiquette a bien été modifiée.`
- L'étiquette est modifiée et est visible dans la liste : : on passe le nom saisi en uppercase
- L'étiquette est mise à jour sur les signalements correspondants
- L'étiquette est mise à jour dans les filtres de la liste signalements et de statistiques

## Supprimer une étiquette
Le [prototype est dispo](https://xd.adobe.com/view/c7ed3944-7189-49c4-a6a3-f9b8ee6f7c28-92be/screen/977348ee-bce0-401a-8dfa-98a6ec4881ef/) en ligne.

### User flow
 1. Accéder à la liste des étiquettes
 2. Cliquer sur le bouton de suppression dans le tableau
 3. Accéder à la modale avec le formulaire de création
	 -  Titre de la modale : `Supprimer l'étiquette : {{name}}` pour le SA, le titre est : `{{Num dpt}} {{nom territoire}} - Supprimer l'étiquette : {{name}}`
	 - Texte : `Vous êtes sur le point de supprimer une étiquette.`
	 `Une fois l'étiquette supprimée :`
	 `- Elle sera retirée de tous les signalements où elle apparaît actuellement`
	 `- Elle ne pourra plus être utilisée dans le filtre Etiquettes de la liste de signalements.`
	 `- Les signalements associés ne seront pas supprimés.`
	 `Si vous recréez une étiquette du même nom par la suite, la nouvelle étiquette ne sera pas automatiquement ajoutée sur les signalements.`
	 - Message d'info : `Voulez-vous vraiment supprimer l'étiquette ?`
 5. Cliquer sur le bouton `Oui, supprimer`

![image](https://github.com/user-attachments/assets/7cb67d0e-0911-48c0-98c2-4f1afd6fffa1)

#### Conséquences
- Retour sur la liste des étiquettes avec un message de succès `L'étiquette a bien été supprimée.`
- L'étiquette est archivée, elle n'apparaît plus dans la liste
- L'étiquette est retirer des signalements correspondants
- L'étiquette est supprimée des filtres de la liste signalements et de statistiques

----

# Gérer les étiquettes d'un signalement
Le [prototype est dispo](https://xd.adobe.com/view/e5855fd5-f654-4198-ab6e-3a6a27e60b65-b0d6/screen/e695a4e1-0ca6-4f62-b524-c4814caeca0d/) en ligne.

**Prérequis** : 
- Avoir un compte actif
- Avoir le rôle agent ou supérieur
- Agent : que le partenaire ait été affecté au signalement et qu'il ait accepté l'affectation
- RT / SA : avoir validé le signalement

![image](https://github.com/user-attachments/assets/720da4c3-cc92-49c5-bac5-58515fd5dc1b)

## Attribuer des étiquettes à un signalement

### User flow : 
 1. Accéder à la fiche signalement
 2. Cliquer sur le bouton `Gérer les étiquettes`
 3. Accéder à la modale qui contient : 
	 - Un titre `Gérer les étiquettes du signalement`
	 - Un texte : `Sélectionnez les étiquettes à attribuer au signalement dans la liste déroulante. Cliquez sur une étiquette pour la retirer du signalement.`
	 - Une colonne intitulée `Sélectionner les étiquettes` contenant une liste déroulante enrichie avec un champ de recherche
	 - Une colonne intitulée `Etiquettes du signalement` contenant les étiquettes sélectionnées, affichées sous forme de labels supprimables.
 4. Choisir les étiquettes dans la liste déroulante enrichie : au fur et à mesure de la sélection, les étiquettes sont affichées sous forme de label supprimable.
    Cliquer sur le bouton `Valider`

### Conséquences 
- Retour à la fiche signalement avec le message de succès `Les étiquettes du signalement ont bien été mises à jour.`
- Les étiquettes sont ajoutées au signalement et visibles sur la fiche signalement

## Retirer des étiquettes à un signalement
### User flow : 
1. Accéder à la fiche signalement
 2. Cliquer sur le bouton `Gérer les étiquettes`
 3. Accéder à la modale qui contient : 
	 - Un titre `Gérer les étiquettes du signalement`
	 - Un texte : `Sélectionnez les étiquettes à attribuer au signalement dans la liste déroulante. Cliquez sur une étiquette pour la retirer du signalement.`
	 - Une colonne intitulée `Sélectionner les étiquettes` contenant une liste déroulante enrichie avec un champ de recherche
	 - Une colonne intitulée `Etiquettes du signalement` contenant les étiquettes sélectionnées, affichées sous forme de labels supprimables.
3. Retirer les étiquettes, 2 manières possibles : 
	- En cliquant sur les labels supprimables
	- En décochant l'étiquette dans la liste déroulante : les labels sont mis à jour au fur et à mesure
4. Cliquer sur le bouton `Valider`

### Conséquences 
- Retour à la fiche signalement avec le message de succès `Les étiquettes du signalement ont bien été mises à jour.`
- Les étiquettes sont retirées du signalement, elles ne sont plus visibles sur la fiche signalement