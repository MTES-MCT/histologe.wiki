# Editer un signalement
Dans le back-office, il est possible de modifier les informations d'un signalement.

## Principes 
- Les désordres renseignés par l'usager ne sont pas modifiables
- Les informations concernant la composition du logement ne sont pas modifiables

Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle agent ou supérieur
- Avoir accepté l'affectation au signalement
- Le signalement est en cours

## Editer l'adresse du signalement
L'édition est accessible quand le statut est en attente (uniquement SA et RT) ou en cours (pour les utilisateurs faisant partie d'un partenaire affecté).

### Flow
1. Accéder au signalement
2. Au niveau de l'adresse, cliquer sur le bouton "Modifier"
3. Accéder à la modale
4. Renseigner les informations (l'adresse postale est un champ autocomplete, comme sur le formulaire FO)
5. Cliquer sur "Valider"

![image](https://github.com/MTES-MCT/histologe/assets/97226289/7b51ff3b-8165-4dc6-85d7-d5902c3011af)

#### Conséquences 
- Retour sur la page signalement avec success message `L'adresse du signalement a bien été modifiée`
- Modification de l'adresse du signalement
- Nouvelle localisation sur la carto
- Création d'un [suivi automatique](/MTES-MCT/histologe/wiki/Suivis-automatiques#suivis-%C3%A9dition-signalement)
- L'EPCI lié à la paire code postal / code INSEE est affiché sous l'adresse

## Passer en logement vacant / logement occupé
### Flow
- Dans le header de la fiche signalement, au dessus des étiquettes est indiqué la situation du logement (logement vacant / logement occupé)
- Seul les RT ont la possibilité de modifier cette valeur

### Conséquence
- En logement vacant les usagers (occupant et tiers déclarant) ne recevront plus de mises à jour sur le dossier, les suivis seront forcément interne. Les usagers pourront continuer à accéder au dossier mais ne pourront plus interagir. 

<img width="577" height="228" alt="Screenshot 2026-02-19 at 16-10-37 #2025-09 Signalement - Signal-Logement" src="https://github.com/user-attachments/assets/65a0e47f-11ff-411d-9dba-d397deed8fef" />
<img width="547" height="175" alt="Screenshot 2026-02-19 at 16-15-04 #2025-09 Signalement - Signal-Logement" src="https://github.com/user-attachments/assets/cd798fdb-58f3-4fe4-bfb2-a7ffeaa257b8" />


## Editer les coordonnées
### Coordonnées du foyer (occupant)
#### Flow
1. Accéder au signalement
2. Dans le bloc "coordonnées occupant", cliquer sur le bouton "Modifier"
3. Accéder à la modale
4. Renseigner les informations
5. Cliquer sur "Valider"

#### Conséquences
- Retour sur la page signalement avec success message `Les coordonnées du foyer ont bien été modifiées`
- Affichage des nouvelles info dans le bloc
- Création d'un [suivi automatique](/MTES-MCT/histologe/wiki/Suivis-automatiques#suivis-%C3%A9dition-signalement)

### Coordonnées du tiers déclarant

#### SI il y a déjà un tiers déclarant

##### Flow
1. Accéder au signalement
2. Dans le bloc "coordonnées tiers", cliquer sur le bouton "Modifier"
3. Accéder à la modale
4. Renseigner les informations
5. Cliquer sur "Valider"

##### Conséquences
- Retour sur la page signalement avec success message `Les coordonnées du tiers déclarant ont bien été modifiées`
- Affichage des nouvelles info dans le bloc
- Création d'un [suivi automatique](/MTES-MCT/histologe/wiki/Suivis-automatiques#suivis-%C3%A9dition-signalement)

#### SI il n'y a aucun tiers déclarant

##### Flow
1. Accéder au signalement
2. Dans le bloc "Coordonnées du tiers déclarant", cliquer sur le bouton "Inviter un tiers sur le dossier"
3. Accéder à la modale
4. Renseigner les informations (Nom, Prénom, E-mail, Téléphone facultatif)
5. Cliquer sur "Valider"

##### Conséquences
- Retour sur la page signalement avec success message `Le tiers aidant a bien été invité.`
- Dans le bloc il est indiqué qu'une invitation est en attente
- Création d'un [suivi automatique](/MTES-MCT/histologe/wiki/Suivis-automatiques#suivis-%C3%A9dition-signalement)
- Le tiers aidant reçoit une invitation par mail qu'il peut accepter ou refuser. 
- S'il la refuse, un suivi est créé et il est à nouveau possible d'inviter un tiers
- S'il l'accepte, un suivi est créé, et ses infos sont affichées dans le bloc. Il doit valider les CGU avant d'accéder au signalement.

### Coordonnées du bailleur
Accessible :
- si le déclarant est locataire
- OU si le type de l'occupant n'est pas bailleur occupant et que le déclarant est tiers, tiers pro ou service secours

#### Flow
1. Accéder au signalement
2. Dans le bloc "coordonnées bailleur", cliquer sur le bouton "Modifier"
3. Accéder à la modale
4. Renseigner les informations
5. Cliquer sur "Valider"

#### Conséquences
- Retour sur la page signalement avec success message `Les coordonnées du bailleur ont bien été modifiées`
- Affichage des nouvelles info dans le bloc
- Création d'un [suivi automatique](/MTES-MCT/histologe/wiki/Suivis-automatiques#suivis-%C3%A9dition-signalement)

### Coordonnées de l'agence
Accessible :
- si le profil du déclarant n'est pas bailleur occupant
- ET si le profil de l'occupant n'est pas bailleur occupant

## Editer les infos sur le logement
### Flow
1. Accéder au signalement
2. Dans l'onglet "Foyer", dans le bloc "informations sur le logement", cliquer sur le bouton "Modifier"
3. Accéder à la modale
4. Renseigner les informations -> Ici, on récupère les champs de la partie "Type et composition" qui ne donne pas lieu à un désordre, soit : 
    - Nb de personnes vivant dans le logement
    - Dont nb. enfants
    - Si enfants de - de 6 ans
    - Autre situation de vulnérabilité (facultatif) 
    - Date arrivée dans le logement (facultatif) 
    - Date d'effet du bail (facultatif)
    - Si BAIL (facultatif) 
    - Invariant fiscal (facultatif)
    - Si Etat des lieux (facultatif) 
    - Si DPE (facultatif) 
    - Classe énergétique 
    - Montant du loyer (facultatif)
    - Paiement loyers à jour (facultatif)
    - Année de construction (facultatif)
    - D'autres occupants de l'immeuble ont rencontré des désordres

5. Cliquer sur "Valider"
<img width="1484" height="790" alt="image" src="https://github.com/user-attachments/assets/49dfa817-571b-49ba-901e-7bf1651f3f9b" />

### Conséquences
- Retour sur la page signalement avec success message `Les informations sur le logement ont bien été modifiées`
- Affichage des nouvelles info dans le bloc
- Création d'un [suivi automatique](/MTES-MCT/histologe/wiki/Suivis-automatiques#suivis-%C3%A9dition-signalement)

## Editer la situation du foyer
### Flow
1. Accéder au signalement
2. Dans le bloc "situation du foyer", cliquer sur le bouton "Modifier"
3. Accéder à la modale
4. Renseigner les informations
5. Cliquer sur "Valider"

![image](https://github.com/MTES-MCT/histologe/assets/97226289/4caf4d68-d293-4411-8a4c-7c72c00f2eb0)

### Conséquences
- Retour sur la page signalement avec success message `La situation du foyer a bien été modifiée`
- Affichage des nouvelles info dans le bloc
- Création d'un [suivi automatique](/MTES-MCT/histologe/wiki/Suivis-automatiques#suivis-%C3%A9dition-signalement)

## Editer la procédure et démarches
### Flow
1. Accéder au signalement
2. Dans le bloc "procédure et démarches", cliquer sur le bouton "Modifier"
3. Accéder à la modale
4. Renseigner les informations
5. Cliquer sur "Valider"

### Conséquences
- Retour sur la page signalement avec success message `Les informations sur la procédure et démarches ont bien été modifiées`
- Affichage des nouvelles info dans le bloc
- Création d'un [suivi automatique](/MTES-MCT/histologe/wiki/Suivis-automatiques#suivis-%C3%A9dition-signalement)