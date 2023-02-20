# Gérer les signalements non décence énergétique
Sommaire : 
- [Afficher les infos NDE](https://github.com/MTES-MCT/histologe/wiki/Gestion-NDE/#afficher-les-infos-nde)
- [Modifier les infos NDE](https://github.com/MTES-MCT/histologe/wiki/Gestion-NDE/#modifier-les-infos-nde)
- [Affecter les partenaires concernés](https://github.com/MTES-MCT/histologe/wiki/Gestion-NDE/#affecter-les-partenaires-concern%C3%A9s)
- [Envoyer un courrier type](https://github.com/MTES-MCT/histologe/wiki/Gestion-NDE/#envoyer-un-courrier-type)

## Afficher les infos NDE
Les infos sur la non décence énergétique sont affichés sur les signalements concernés, pour :
- Les super admin
- Les responsables territoire sur les territoires d'expérimentation
- Les partenaires affectés au signalement ET ayant la compétence "Non décence énergétique"

### Infos sur le listing
Sur la liste des signalements, une icône (umbrella-line) est ajoutée à droite de la criticité du signalement.    
Un filtre "Non décence énergétique" est également ajouter, pour filtrer les signalements concernés : 
- Tous
- Non décence avérée
- A vérifier
- Logement décent

### Infos sur le détail du signalement
Voir [la maquette](https://xd.adobe.com/view/3fe7a859-dfae-4bc6-99a6-650ce6a179d5-6ab4/)
- Ajout d'un label "Non décence énergétique" sous le titre du signalement
- Ajout d'une box déroulante "Non décence énergétique" reprenant les informations saisies par l'usager

![image](https://user-images.githubusercontent.com/97226289/220177571-65d95d7b-8ade-4400-9789-8659d2efe64e.png)

Le label change en fonction des infos :     
![image](https://user-images.githubusercontent.com/97226289/220177692-448433e6-681a-491c-9a6b-3d6c9e652600.png)
![image](https://user-images.githubusercontent.com/97226289/220177772-31968d12-08c6-4d7b-88d4-26017132e18b.png)

### Infos sur le dashboard
Sur les territoires d'expérimentation et pour les rôles définis, on ajoute une carte "Non décence énergétique" sur le tableau de bord. Elle permet une redirection vers le listing des signalements avec le filtre "NDE> Tous" actif. 

La carte présentera les infos suivantes : 
- Rôle Agent & admin partenaire :
    - Label "{nb} nouveaux" pour les affectations en attente
    - Label "{nb} en cours" pour les affectations acceptées
 - Rôle Resp. territoire & super admin
     - Label "{nb} nouveaux" pour les signalements à affecter
     - Label "{nb} en cours" pour les signalements en cours

-----

## Modifier les infos NDE
![image](https://user-images.githubusercontent.com/97226289/220177896-ba64232d-79b3-4c56-acfb-f53b7bbd1691.png)

### Prérequis : 
- Avoir le rôle resp. territoire ou super admin
- Avoir le rôle agent ou admin partenaire + la compétence "non décence énergétique"
- Être sur un territoire d'expérimentation
- Signalement accepté + tagué "non décence énergétique" 

### User flow : 
1. Accéder à la fiche signalement
2. Dans la box NDE, cliquer sur le bouton "Modifier"
3. Modifier les infos dans [la modale](https://xd.adobe.com/view/3fe7a859-dfae-4bc6-99a6-650ce6a179d5-6ab4/screen/cd44c053-6495-41fc-a217-d207f484df04/)
4. Cliquer sur le bouton "Valider"

### Conséquences : 
- Retour sur fiche signalement avec success message "Les informations concernant la non décence énergétique ont bien été modifiées."
- MAJ des infos dans la box
- Calcul du seuil de non décence fait -> modification du label en conséquences

-----

## Affecter les partenaires concernés
### Prérequis : 
- Avoir le rôle resp. territoire ou super admin
- Être sur un territoire d'expérimentation
- Signalement accepté + tagué "non décence énergétique" **avérée ou à vérifier**

### User flow : 
1. Accéder à la fiche signalement
2. Cliquer sur le bouton "Affecter des partenaires"
3. Dans la modale, sélection des partenaires avec la compétence "Non décence énergétique" sont affichés en premier avec un titre "Non décence énergétique" puis la liste des partenaires concernés. 
4. Cliquer sur "affecter partenaire(s)"

### Conséquences : 
- Retour sur fiche signalement avec success message
- Envoi d'une notif + un email nouvelle affectation 
- MAJ des compteurs sur les dashboards des agents & admin partenaires 

-----

## Envoyer un courrier type
Dans le cadre de la procédure de NDE, [6 courriers type](https://drive.google.com/drive/u/0/folders/1jcYWvI92Bqk9nYZJgeiUTytYrWXuWn0u) sont utilisés :
1. Demande de transmission d'une copie d'un DPE
2. Information au bailleur - Mise en conformité
3. Mise en demeure
4. Invitation à contacter l'ADIL
5. Engagement du bailleur à réaliser des travaux
6. Saisine de la Commission départementale de conciliation

Pour permettre de faciliter le traitement, l'idée est que les agents puissent sélectionner un ou plusieurs courriers types dans une base documentaire et les joindre aux suivis envoyés aux usagers.

### Prérequis : 
- Avoir le rôle resp. territoire ou super admin
- Avoir le rôle agent ou admin partenaire + la compétence "non décence énergétique"
- Être sur un territoire d'expérimentation
- Signalement accepté + tagué "non décence énergétique" 

### User flow
8. Accéder à la fiche signalement
9. Aller à la partie "Nouveau suivi"
10. Saisir un suivi (10 caractères mini)
11. Cliquer sur "Partager un document"
12. Sélectionner un document dans la liste
13. Cliquer sur "Enregistrer" ou "Enregistrer et envoyer à l'usager"

### Conséquences
- MAJ de la page avec success message "Le suivi a bien été publié."
- Envoi d'une notification & email "nouveau suivi" aux partenaires
- Si concerné : envoi d'un email "nouveau suivi" à l'usager
