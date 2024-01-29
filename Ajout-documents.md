# Gestion des documents et photos d'un signalement
## Sommaire
- [Principes](/MTES-MCT/histologe/wiki/Ajout-documents#Principes)
- [Ajout de documents par l'usager (FO)](/MTES-MCT/histologe/wiki/Ajout-documents#ajout-de-documents-par-lusager-fo)
    - [Depuis le formulaire](/MTES-MCT/histologe/wiki/Ajout-documents#ajouter-un-document-depuis-le-formulaire)
    - [Depuis la page de suivi actuelle](/MTES-MCT/histologe/wiki/Ajout-documents#ajouter-un-document-depuis-la-page-de-suivi-actuelle)
    - [Depuis la nouvelle page de suivi](/MTES-MCT/histologe/wiki/Ajout-documents#ajouter-un-document-ou-une-photo-depuis-la-nouvelle-page-de-suivi)
- [Ajout de document par les partenaires (BO)](/MTES-MCT/histologe/wiki/Ajout-documents#ajout-de-documents-par-les-agents-bo)
    - [Ajouter des documents partenaires](/MTES-MCT/histologe/wiki/Ajout-documents#ajouter-des-documents-partenaires)
    - [Ajouter des documents sur la situation usager](/MTES-MCT/histologe/wiki/Ajout-documents#ajouter-des-documents-sur-la-situation-usager)
    - [Visite : ajouter un CR ou des photos](/MTES-MCT/histologe/wiki/Ajout-documents#visite--ajout-du-cr-et--ou-de-photos)
    - [Ajouter des photos au signalement](/MTES-MCT/histologe/wiki/Ajout-documents#ajouter-des-photos-au-signalement)
- [BO - Editer les documents et photos](/MTES-MCT/histologe/wiki/Ajout-documents#bo---editer-les-documents-et-photos)
- [BO - Supprimer les documents et photos](/MTES-MCT/histologe/wiki/Ajout-documents#bo---supprimer-les-documents-et-photos)

## Principes
Plusieurs documents peuvent être rattachés à un signalement. Les documents peuvent avoir 2 sources :
- L'usager qui les uploadent depuis le formulaire ou depuis la page de suivi
- Les agents qui les uploadent depuis le BO

**Chaque document a :**
- Un nom (nom du fichier)
- Un type
- Une source : le type d'utilisateur qui l'a ajouté
- Une date d'upload

**Types de documents**
- Situation du foyer
    - Bail
    - DPE
    - Etat des lieux
    - Diagnostic plomb amiante
- Procédure
    - Mise en demeure
    - Rapport de visite
    - Arrêté municipal
    - Arrêté préfectoral
    - Saisine
- Bailleur
    - Devis pour travaux
    - Réponse bailleur
- Autre

**Chaque photo a**
- Un nom (nom du fichier)
- Un type
- Une description (désordre pour les photos situation / description pour les photos visite)
- Une source : le type d'utilisateur qui l'a ajouté
- Une date d'upload

**Types de photos**
- Situation
- Visite

**Formats acceptés :** 
- PDF, ODF
- DOC, DOCX, ODT
- Images (JPG, PNG)

**Poids max. par fichier:** 10 Mo

-----

## Ajout de documents par l'usager (FO)

![Filtres listing signalement - Gestion de doc - FO (1)](https://github.com/MTES-MCT/histologe/assets/97226289/536db458-507c-4b95-be95-fbf4fcc2c327)

### Types de document
- Situation du foyer : 
    - Bail
    - DPE
    - Etat des lieux
    - Diagnostic plomb amiante
- Bailleur :
    - Devis pour travaux
    - Réponse bailleur
- Autre

### Types de photos
- Photos rattachées à des désordres
- Autre

### Ajouter un document depuis le formulaire
Lorsque l'usager ajoute un document depuis le formulaire, son type est défini par l'endroit où il est ajouté.     
Exemple : si l'usager ajoute un document via le champ "Ajouter le bail" : le type du document sera "Bail".     
Exemple : si l'usager ajoute une photo avec un désordre : la photo sera rattachée à ce désordre

### Ajouter un document depuis la page de suivi actuelle
#### Flow
1. Le user accède à la page de suivi
2. Le user saisi un message
3. Le user clique sur ajout document ou photo
4. Le user sélectionne le fichier sur son appareil
5. Le user envoie son message

#### Conséquences
- Retour à la page de suivi avec success message `Votre message a bien été envoyé.`
- Les documents et photos sont enregistrées avec le type "Autre" et visibles dans la partie déclaration usager du BO
- Un nouveau suivi est créé

### Ajouter un document ou une photo depuis la nouvelle page de suivi
#### Flow document
1. Le user accède à la page de suivi
2. Le user saisi un message
3. Le user clique sur le bouton d'ajout de document
4. Le user qualifie ses doc dans la modale
5. Le user enregistre la modale
6. Le user envoie son message

#### Flow photo
1. Le user accède à la page de suivi
2. Le user saisi un message
3. Le user clique sur le bouton d'ajout de photo
4. Le user sélectionne ses photos
5. Le user enregistre la modale
6. Le user envoie son message

#### Conséquences
- Retour à la page de suivi avec success message `Votre message a bien été envoyé.`
- Les photos sont enregistrées avec le type "Autre" et visibles dans la partie déclaration usager du BO
- Les documents sont enregistrés avec le type sélectionné et visibles dans la partie déclaration usager du BO
- Un nouveau suivi est créé 
-------

## Ajout de documents par les agents (BO)

![Filtres listing signalement - Gestion de doc - BO](https://github.com/MTES-MCT/histologe/assets/97226289/a9a44f3a-734f-4b34-a320-6a2717d235fa)

### Types de document
Les documents sont de différents types, organisés en catégories : 
- Procédure
    - Mise en demeure
    - Rapport de visite
    - Arrêté municipal
    - Arrêté préfectoral
    - Saisine
- Bailleur
    - Devis pour travaux
    - Réponse bailleur
- Autre

### Ajouter des documents partenaires
#### Conditions
- Avoir un compte actif sur la plateforme
- Avoir le rôle agent ou supérieur
- Signalement statut en cours
- Affectation acceptée (pour les agents et admin partenaire) 

![image](https://github.com/MTES-MCT/histologe/assets/97226289/7a7ba028-e45f-4ad0-8030-4da5095626ab)

#### Flow
1. Accès au signalement
2. Accès à la partie "Documents partenaires"
3. Clic sur le bouton "Ajouter des documents"
4. Ouverture de la modale "Ajouter des documents" qui comprend : 
    - Un titre
    - Un message d'intro : `Ajouter un ou plusieurs documents. Pour chaque document, veuillez renseigner son type.`
    - Un message info: `Pour ajouter des documents de type Bail, DPE, Diagnostic et Etat des lieux, rendez-vous dans la partie "Déclaration usager"`
    - Un champ drag n drop
    - Un bouton "Parcourir"
    - Une zone d'action avec deux boutons : un "Annuler" et un "Valider"
5. Clic sur upload (ou drag n drop des documents)
6. Pour chaque document, on affiche : 
    - Le nom du fichier
    - L'état du téléchargement
    - Un menu déroulant "type" parmi lequel l'agent doit sélectionner le type du document (parmi les catégories Procédure / Bailleur / Autre)
7. Une fois les champs remplis, clic sur "Valider"

#### Conséquences
- Fermeture de la modale, actualisation de la page signalement
- Affichage d'un success message en haut : `Les documents ont bien été ajoutés.`
- Les documents sont ajoutés et visibles dans la partie "Documents partenaires"
- Un suivi automatique est créé

### Liste des documents partenaires
![image](https://github.com/MTES-MCT/histologe/assets/97226289/40bc43d5-531d-43a8-80a7-c64ed94c91d6)

Sur la fiche du signalement, une liste des documents partenaires est disponible en fin de page. Pour chaque document, elle comprend : 
- La date d'ajout
- Le nom du document (tronqué si trop long)
- Le type de document
- L'auteur du document (le partenaire + user l'ayant ajouté)
- Des boutons d'actions : 
    - Un bouton afficher : ouvre le document dans un nouvel onglet
    - Un bouton éditer : permet de modifier le type de document (disponible pour l'auteur et le RT)
    - Un bouton supprimer : supprimer le document (disponible pour l'auteur et le RT)

### Ajouter des documents sur la situation usager
#### Conditions
- Avoir un compte actif sur la plateforme
- Avoir le rôle agent ou supérieur
- Signalement statut en cours
- Affectation acceptée (pour les agents et admin partenaire) 

#### Flow
1. Accès au signalement
2. Accès à la partie "Déclaration usager"
3. Clic sur le bouton "Ajouter des documents"
4. Ouverture de la modale "Ajouter des documents" qui comprend : 
    - Un titre
    - Un message d'intro : `Ajouter un ou plusieurs documents fournis par l'usager. Pour chaque document, veuillez renseigner son type.`
    - Un message info: `Pour ajouter des documents concernant la procédure ou le bailleur, rendez-vous dans la partie "Documents partenaires".`
    - Un champ drag n drop
    - Un bouton "Parcourir"
    - Un message d'avertissement: `Ces documents seront partagés à l'usager. Une fois validés, ils ne pourront plus être supprimés.`
    - Une zone d'action avec deux boutons : un "Annuler" et un "Valider"
5. Clic sur upload (ou drag n drop des documents)
6. Pour chaque document, on affiche : 
    - Le nom du fichier
    - L'état du téléchargement
    - Un menu déroulant "type" parmi lequel l'agent doit sélectionner le type du document (dans la catégorie Situation du foyer)
7. Une fois les champs remplis, clic sur "Valider"

#### Conséquences
- Fermeture de la modale, actualisation de la page signalement
- Affichage d'un success message en haut : `Les documents ont bien été ajoutés.`
- Les documents sont ajoutés et visibles dans la partie "Déclaration usager"
- Un suivi automatique est créé

#### Liste des documents usager
![image](https://github.com/MTES-MCT/histologe/assets/97226289/0322f465-1b0a-480b-8f73-b2314b3fd667)

Sur la fiche du signalement, une liste des documents partenaires est disponible en fin de page. Pour chaque document, elle comprend : 
- La date d'ajout
- Le nom du document (tronqué si trop long)
- Le type de document
- L'auteur du document (le partenaire + user l'ayant ajouté OU "Usager")
- Des boutons d'actions : 
    - Un bouton afficher : ouvre le document dans un nouvel onglet
    - Un bouton éditer : permet de modifier le type de document (disponible pour l'auteur et le RT) -> uniquement sur ceux ajoutés depuis le BO

### Visite : ajout du CR et / ou de photos
- [Cf. Confirmer une visite](https://github.com/MTES-MCT/histologe/wiki/Visite#confirmer-une-visite)
- [Cf. Ajouter une visite dans le passé](https://github.com/MTES-MCT/histologe/wiki/Visite#d%C3%A9finir-une-date-de-visite-dans-le-pass%C3%A9)
- [Cf. Ajouter un rapport de visite](https://github.com/MTES-MCT/histologe/wiki/Visite#ajouter-un-rapport-de-visite-a-posteriori)


### Ajouter des photos au signalement
![image](https://github.com/MTES-MCT/histologe/assets/97226289/746e0433-0f2a-4b5b-8436-955248cd120a)

#### Flow
1. Accès au signalement
2. Accès à la partie "Déclaration usager"
3. Clic sur le bouton "Ajouter des photos"
4. Ouverture de la modale "Ajouter des photos" qui comprend : 
    - Un titre
    - Un message d'intro : `Ajouter une ou plusieurs photos au signalement. Pour chaque photo, veuillez sélectionner le désordre auquel elle est rattachée. Si vous ne trouvez pas le désordre, sélectionnez "Autre".`
    - Un champ drag n drop
    - Un bouton "Parcourir"
    - Un message d'avertissement: `Ces photos seront partagées à l'usager. Une fois validées, elles ne pourront plus être supprimées.`
    - Une zone d'action avec deux boutons : un "Annuler" et un "Valider"
5. Clic sur upload (ou drag n drop des documents)
6. Pour chaque photo, on affiche : 
    - Le nom du fichier
    - L'état du téléchargement
    - Un menu déroulant "Désordre" parmi lequel l'agent doit sélectionner le désordre correspondant, parmi ceux sélectionnés dans le signalement
7. Une fois les champs remplis, clic sur "Valider"

#### Conséquences
- Fermeture de la modale, actualisation de la page signalement
- Affichage d'un success message en haut : `Les photos ont bien été ajoutées.`
- Les photos sont ajoutées et visibles dans la partie "Déclaration usager"
- Un suivi automatique est créé

#### Liste des photos
Sur la fiche du signalement, une liste des photos est disponible dans la déclaration usager. Pour chaque photo, on affiche :
- Une miniature
- Un bouton "afficher" -> Affiche la photo en mode album photo
- Un bouton "éditer" -> permet d'éditer le désordre associé

#### Mode "Album"
Quand on clique sur le bouton `Afficher`, la photo est affichée en plein écran, en mode album.    

![image](https://github.com/MTES-MCT/histologe/assets/97226289/7e021fb9-b882-4a00-b00b-4d4255141f1f)

On affiche à l'écran : 
- La photo format portrait ou paysage (suivant son orientation d'origine)
- Le titre de l'album et position de la photo dans l'album (ex. : `Photos de la situation : 1/6`)
- Un bouton précédent et un bouton suivant respectivement à gauche et à droite de la photo
- En légende : le désordre concerné puis `Photo ajoutée par {{nom}} - {{partenaire}}`*
- Un bouton "Fermer" sous forme de lien en haut à droite de la photo

*Si la photo est ajoutée par l'usager on affiche `Photo ajoutée par l'usager`

---- 
## BO - Editer les documents et photos
### Editer les documents partenaires
**Condition**
- Avoir ajouté le document OU avoir le rôle RT ou supérieur
- Signalement en cours

![image](https://github.com/MTES-MCT/histologe/assets/97226289/828cd304-7a5f-41a2-83c3-918cf6b40141)

**Flow**
1. Clic sur le bouton d'édition
2. Affichage d'une modale avec 
   - Titre : Editer le document
   - Nom du fichier
   - Menu déroulant `Type`
   - Zone d'action avec boutons Annuler et Valider
3. Sélection du type
4. Clic sur Valider

**Conséquences**
- Retour sur la page signalement avec le success message `Le document a bien été modifié.`
- Changements visibles dans la liste des documents partenaires

### Editer les documents situation usager
**Condition**
- Avoir ajouté le document OU avoir le rôle RT ou supérieur
- Signalement en cours

**Flow**
1. Clic sur le bouton d'édition
2. Affichage d'une modale avec 
   - Titre : Editer le document
   - Nom du fichier
   - Ajouté le {{date}} par {{partenaire}} - {{agent}}
   - Menu déroulant `Type`
   - Zone d'action avec boutons Annuler et Valider
3. Sélection du type
4. Clic sur Valider

**Conséquences**
- Retour sur la page signalement avec le success message `Le document a bien été modifié.`
- Changements visibles dans la liste des documents déclaration usager

### Editer les photos situation usager
**Condition**
- Avoir ajouté la photo OU avoir le rôle RT ou supérieur
- Signalement en cours

**Flow**
1. Clic sur le bouton d'édition
2. Affichage d'une modale avec 
   - Titre : Editer la photo
   - Nom du fichier
   - Ajouté le {{date}} par {{partenaire}} - {{agent}} (ou "usager")
   - Miniature
   - Menu déroulant `Désordre`
   - Zone d'action avec boutons Annuler et Valider
3. Sélection du désordre associé
4. Clic sur Valider

**Conséquences**
- Retour sur la page signalement avec le success message `La photo a bien été modifiée.`
- Changements visibles dans la liste des désordres et dans l'affichage album de la photo 

---- 
## BO - Supprimer les documents et photos
### Supprimer les documents partenaires
**Condition**
- Avoir ajouté le document OU avoir le rôle RT ou supérieur
- Signalement en cours

**Flow**
1. Clic sur le bouton de suppression 
2. Affichage d'une modale de validation: 
    - Titre : Supprimer le document
    - Texte: "Vous êtes sur le point de supprimer le document {{nom}}. Une fois supprimé, le document ne sera plus visible dans le signalement. Voulez-vous vraiment supprimer ce document ?"
    - Zone d'action: boutons "Supprimer le document" et "Annuler"
4. Clic sur supprimer

**Conséquences**
- Retour sur la page signalement avec le success message `Le document a bien été supprimé.`
- Changements visibles dans la liste des documents partenaires
- Ajout d'un suivi automatique