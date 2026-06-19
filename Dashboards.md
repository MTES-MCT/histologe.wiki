# Tableau de bord V2

### Ressources
- [Prototype RT](https://xd.adobe.com/view/a0e0e405-170d-4206-a702-ef1bd1dfa1c9-f5b3/specs/)
- [Picto DSFR en svg](https://drive.google.com/drive/u/0/folders/18q2rOlLm-HhRxJBbiCwdA4SYAqZahIck) 

## Structure 

**Principes généraux** : 
- Le tableau de bord est séparé en onglets, variant en fonction du rôle et des droits de l'utilisateur actif
- Sur chaque onglet, un compteur indique le nombre de dossiers trouvés (il y a un cache de 5 minutes sur ces compteurs)
- Au sein des onglets, les contenus sont séparés en section 
   - une section correspond à une liste de dossiers répondant à une règle
   - on affiche 5 dossiers par section puis un lien renvoyant vers la liste des signalements filtrée selon les conditions de la section
   - Le lien est affiché uniquement s'il y a + de 5 dossiers 
   - une section a un champ tri
   - une section peut avoir des filtres
- Le contenu des sections diffère en fonction du rôle de l'utilisateur actif
- Le SA et les utilisateurs multi-territoires ont un filtre "Territoire" dans l'en-tête du tableau de bord, leur permettant de filtrer le contenu des onglets pour un territoire donné.



## Onglet Accueil
<img width="746" height="872" alt="image" src="https://github.com/user-attachments/assets/2e519e5a-6311-413b-9d18-5ddacf1faf40" />


###  Liste Vos dernières actions 
#### `Agent` - `RT` - `SA`
- Liste **paginée** des derniers dossiers sur lesquels l'utilisateur actif a effectué une action sur les 3 derniers mois
- Classée du plus récent au plus ancien
- Picto DSFR > Digital > Calendar

**Colonnes** 

| Référence | Votre dernière action | Action depuis | Bouton
| :---- | :---- | :---- | :---- 
| Référence et nom prénom du dossier <br/> Statut du signalement avec pastille (vert success = en cours / warning = nouveau / Gris = fermé / rouge = refusé) | Titre de la dernière action de l'utilisateur actif + date de l'action | Sous forme de label, indique si une autre action a été faite depuis (gris = non / vert = oui) | Bouton icône renvoyant vers le dossier

### Widgets administrer mon territoire
NB : pour le SA modifier le titre en `Administrer les territoires`
#### `SA`
- Démarches accélérées : nouveaux messages usager : 
    - Titre :  Démarches accélérées : nouveaux messages usager
    - Label : X nouveaux messages usager (x = le nombre de signalements en démarche accélérée avec un nouveau message usager non vu par l'utilisateur) couleur jaune nouille
    - Lien vers la liste des signalements en cours de démarche accélérée filtrée
- Démarches accélérées : nouveaux messages bailleur : 
    - Titre :  Démarches accélérées : nouveaux messages bailleur
    - Label : X nouveaux messages usager (x = le nombre de signalements en démarche accélérée avec un nouveau message bailleur non vu par l'utilisateur) couleur jaune nouille
    - Lien vers la liste des signalements en cours de démarche accélérée filtrée
#### `RT` - `SA`
- Démarches accélérées (parc privé) : 
    - Titre :  Démarches accélérées (parc privé)
    - Label : X démarche en cours (x = le nombre de signalements en démarche accélérée) couleur bleu info
    - Lien vers la liste des signalements en cours de démarche accélérée
- Evénements : 
    - Titre :  Nom du prochain événement correspondant à l'utilisateur connecté (par exemple Club Utilisateurs (RT)
    - Label : Date dd/mm/yyyy hh:mm couleur bleu info
    - Lien vers le club
- Comptes bientôt archivés : [Carte](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/carte) horizontale avec picto DSFR > System > warning
    - Titre :  Comptes bientôt archivés
    - Label : X comptes (x = le nombre de compte qui va être bientôt archivés) couleur orange warning
    - Lien vers la liste des comptes inactifs
- Agents avec un problème d'e-mail : 
    - Titre :  Agents avec un problème d'e-mail
    - Label : X agent (x = le nombre d'agent qui ont des soucis à recevoir les e-mails) couleur orange warning
    - Lien vers la liste des utilisateurs avec le filtre "problème d'adresse e-mail" actif
- Partenaires non notifiables : [Carte](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants/carte) horizontale avec picto DSFR > System > notification
    - Titre :  Partenaires non notifiables
    - Label : X Partenaires (x = le nombre de partenaires qui ne reçoit pas d'email) couleur bleu info
    - Lien vers la liste des partenaires avec le filtre "partenaire non notifiables" actif
- Interfaçages SI externes Carte horizontale avec picto DSFR > System > system
    - Titre : Connexions SI externes
    - Label : X partenaires connectés (X = le nombre de partenaires du territoire avec un interfaçage actif) couleur bleu info
    - Lien vers la liste des partenaires avec un nouveau filtre "Connexion externe" > oui
    
### Quelques chiffres
>[!WARNING]
> Dans un premier temps, on ne met pas cette partie statistiques, on va prendre un temps de travail pour définir ce qu'on veut mettre par rôle

#### `Agent` - `RT` - `SA`
- Donut `Répartition des signalements par statut`
    - RT : la part de dossiers en fonction du statut sur le territoire
    - Agent et partner admin : la part de dossiers en fonction du statut pour le partenaire
    - SA : sur tous les territoires OU le territoire filtré
- Donut `Répartition des suivis par type`
    - RT : part de suivis en fonction du type (partenaires, usager, automatiques) pour tout le territoire
    - Agent et partner admin : pour le partenaire
    - SA : sur tous les territoires OU le territoire filtré
- Nombre `Délai moyen pour valider un dossier`
    - RT : moyenne du délai pour accepter un dossier sur le territoire
    - Agent et partner admin : moyenne du délai pour accepter une affectation
    - SA : moyenne du délai pour accepter un dossier sur tous les territoires OU le territoire filtré
- Nombre `Délai moyen pour fermer un dossier`
    - RT : moyenne du délai pour fermer un dossier sur le territoire
    - Agent et partner admin : moyenne du délai pour fermer un dossier pour son partenaire
    - SA : moyenne du délai pour fermer un dossier sur tous les territoires OU le territoire filtré

NB : pour les utilisateurs multi-territoires, on fait les moyennes pour tous leurs territoires si pas de filtre territoire actif.

### Connexion SI externes
####  `SA`
Le tableau avec la liste des connexions Esabora / SISH etc. est déplacé dans une liste dans les outils SA. 
Sur le tableau de bord, on affiche 
- un message pour dire s’il y a eu un problème ou non 
    - Si pas de prob : bandeau info importante couleur bleu info `Aucune erreur détectée ces dernières 24 heures.`
    - Si problème dans les dernières 24h : bandeau info importante couleur orange warning `Une erreur de synchronisation a été détectée le DD/MM/YYYY à HH:MM.`
- la date et heure de dernière synchro
- Un lien vers la liste des connexions (voir ticket dédié)



## Onglet Nouveaux dossiers
>[!NOTE]
> La phrase d'intro sous le titre de l'onglet change pour les agents. Pour les agents, on affiche `Vérifiez les dossiers auxquels vous avez été affecté et acceptez vos affectations !`

![Image](https://github.com/user-attachments/assets/f6e64f82-ea08-4c4a-ac9a-86d4184beec1)

###  Dossiers déposés depuis le formulaire usager
#####  `RT` - `SA`
Regroupe les dossiers avec le statut nouveau, déposés depuis le formulaire FO (ancien et nouveau) et par import.
- Picto DSFR > Documents > press-card
- Tri : 
    - Date la plus récente (du plus récent au plus ancien) = tri par défaut
    - Date la plus ancienne (de la plus ancienne à la plus récente)
    - Ordre alphabétique (A > Z) = sur le nom associé au dossier
    - Ordre alphabétique (Z > A) 

**Colonnes**
| Profil déclarant | Référence | Déposé le | Parc | Bouton
| :---- | :---- | :---- | :---- | :---- |
| Label avec le type de profil du déclarant, couleur **yellow-tournesol-950**  | Ref du dossier + nom prénom + adresse du logement | Date de dépôt DD/MM/YYYY | Label bleu info indiqué `Public` si parc social, `Privé` si non et `Non renseigné` si ne sait pas |Bouton icône renvoyant vers le dossier

### Dossiers déposés depuis le formulaire pro
#####  `RT` - `SA`
Regroupe les dossiers avec le statut nouveau, déposés depuis le formulaire pro (BO), depuis le formulaire Service Secours ou via API.
- Picto DSFR > Documents > document
- Tri : 
    - Date la plus récente (du plus récent au plus ancien) = tri par défaut
    - Date la plus ancienne (de la plus ancienne à la plus récente)
    - Ordre alphabétique (A > Z) = sur le nom associé au dossier
    - Ordre alphabétique (Z > A) 

**Colonnes**
| Référence | Déposé le | Déposé par | Parc | Bouton
| :---- | :---- | :---- | :---- | :---
| Ref du dossier + nom prénom + adresse du logement | Date de dépôt DD/MM/YYYY | Nom de l'agent + nom du partenaire de l'agent | Label bleu info indiqué `Public` si parc social, `Privé` si non et `Non renseigné` si ne sait pas |Bouton icône renvoyant vers le dossier

###  Dossiers non affectés aux partenaires
#####  `RT` - `SA` - ~`Agent avec droits affectation`~
Regroupe les dossiers validés mais qui n’ont aucune affectation (normalement il y en a peu)
- Picto DSFR > Documents > document-search
- Tri : 
    - Validation la plus récente (du plus récent au plus ancien) 
    - Validation la plus ancienne (de la plus ancienne à la plus récente) = tri par défaut
    - Ordre alphabétique (A > Z) = sur le nom associé au dossier
    - Ordre alphabétique (Z > A) 

**Colonnes**
| Référence | Déposé le | Validé le | Parc | Bouton
| :---- | :---- | :---- | :---- | :---
| Ref du dossier + nom prénom + adresse du logement | Date de dépôt DD/MM/YYYY + profil déclarant |  Date de validation DD/MM/YYYY + Nom du user qui a validé + partenaire | Label bleu info indiqué `Public` si parc social, `Privé` si non et `Non renseigné` si ne sait pas |Bouton icône renvoyant vers le dossier

###  Nouveaux dossiers
#####  `Agent` 
Pour les agents, on ne fait pas de distinctions sur l'origine du dossier (formulaire FO ou pro). 
Il s'agit des nouvelles affectations, pas encore acceptée par le partenaire 

- Picto DSFR > Documents > press-card
- Tri : 
    - Date la plus récente (du plus récent au plus ancien) = tri par défaut
    - Date la plus ancienne (de la plus ancienne à la plus récente)
    - Ordre alphabétique (A > Z) = sur le nom associé au dossier
    - Ordre alphabétique (Z > A) 
- On affiche les mêmes colonnes que pour les "dossiers déposés depuis le formulaire usagers" 



## Onglet A fermer
> [!WARNING]
> Cet onglet n'est pas affiché pour les agents ni les admin partenaires

<img width="746" height="872" alt="image" src="https://github.com/user-attachments/assets/268f6edb-5bad-43d4-92d5-7bdd41bbc147" />


###  Dossiers fermés par tous les partenaires
#####  `RT` - `SA`
Regroupe les dossiers ouverts mais fermés par tous les partenaires affectés
- Picto DSFR >  System > success
- Tri : 
    - `Fermeture la plus ancienne` (de la plus ancienne à la plus récente) = tri par défaut
    - `Fermeture la plus récente` (du plus récent au plus ancien) 

**Colonnes**
| Clôture partenaire le | Référence | Bouton
| :---- | :---- | :---- 
| Date de la dernière clôture partenaire sur le dossier | Ref du dossier + nom prénom + adresse du logement | Bouton icône renvoyant vers le dossier

###  Dossiers fermés par les communes
#####  `RT` - `SA`
Regroupe les dossiers ouverts mais fermés par les partenaires affectés de type commune
- Picto DSFR >  System > success
- Tri : 
    - `Fermeture la plus ancienne` (de la plus ancienne à la plus récente) = tri par défaut
    - `Fermeture la plus récente` (du plus récent au plus ancien) 

**Colonnes**
| Clôture commune le | Référence | Bouton
| :---- | :---- | :---- 
| Date de la dernière clôture commune sur le dossier | Ref du dossier + nom prénom + adresse du logement | Bouton icône renvoyant vers le dossier

###  Demandes de fermeture par l'usager
#####  `RT` - `SA`
Regroupe les dossiers où une demande de fermeture par l’usager (demandes suite au clic dans le 3eme mail de relance + demandes d'arrêt de procédure faites depuis le nouvel espace usager)
- Picto DSFR > System > error
- Tri : 
    - `Demande la plus ancienne` (de la plus ancienne à la plus récente) = tri par défaut
    - `Demande la plus récente` (du plus récent au plus ancien) 

**Colonnes**
| Demande faite il y a | Référence | Demande faite par | Bouton
| :---- | :---- | :---- | :---- 
| Sous forme de label : nombre de jours (si > 365 = couleur rouge / si entre 181 et 365 jours = couleur orange / si entre 91 et 180 jours = couleur jaune / si > 90 jours = couleur verte) | Ref du dossier + nom prénom + adresse du logement | Soit OCCUPANT soit TIERS + date de la demande DD/MM/YYYY | Bouton icône renvoyant vers le dossier

###  Dossiers avec au moins 3 relances usager restées sans réponse
#####  `RT` - `SA`
Regroupe les dossiers avec 3 relances usagers restées sans réponse sauf que cette fois-ci on **exclut les dossiers où l’usager a répondu à une relance et n’a pas eu de réponse ensuite.**
> [!IMPORTANT]
> Il faut compléter la règle actuelle "après 3 relances sans réponse" en EXCLUANT les dossiers qui répondent au critère : une relance auto suivi d'un message usager lui-même suivi de AUCUN message partenaire visible par l'usager 
> -> ces signalements seront affichés dans la partie "messages usagers"

- Picto DSFR > System > information
- Tri : 
    - `Nombre de relances décroissant` (du plus grand au plus petit) = tri par défaut
    - `Nombre de relances décroissant` (du plus petite au plus grand) 

NB : on peut avoir plusieurs dossiers avec le même nombre de relances, dans ce cas on les affiche aussi par date de première relance antéchronologique.

**Colonnes**
| Nbr. relances | Référence | Première relance le | Dernier suivi partagé à l'usager | Bouton
| :---- | :---- | :---- | :---- | :---- 
| Sous forme de label : nombre de relances sans réponse (si > 10 = couleur rouge / si entre 4 et 10 = couleur orange / si 3 = couleur jaune) | Ref du dossier + nom prénom + adresse du logement | date de la première relance : DD/MM/YYYY | Date du dernier suivi visible par l'usager DD/MM/YYYY + type de suivi (automatique ou partenaire) | Bouton icône renvoyant vers le dossier





## Onglet Messages usagers
> [!NOTE]
> Dans le cadre de la gestion des dossiers par agent, on ajoute un label cliquable _Afficher uniquement mes dossiers_ pour tous les rôles.
> - Il est coché par défaut pour les agents
> - Il n'est pas actif par défaut pour les Admin partenaire, RT et SA
> voir #4317 pour le détail

###  Nouveaux messages
#####  `RT` - `SA` - `Agent` 
Regroupe les messages usagers spontanés, c'est-à-dire les messages usagers qui ne font pas suite à une relance auto.
- Picto DSFR >  Digital > mail-send
- Tri : 
    - `Message le plus ancien` (de la plus ancienne à la plus récente) = tri par défaut
    - `Message le plus récent` (du plus récent au plus ancien) 

**Colonnes**
| Message reçu le | Référence | Message envoyé par | Bouton
| :---- | :---- | :---- | :----
| Date et heure du message DD/MM/YYYY à HH:MM | Ref du dossier + nom prénom + adresse du logement | Envoyé par type Occupant ou Tiers + nom prénom de l'auteur | Bouton icône renvoyant vers le dossier

####  Messages après fermeture
#####  `RT` - `SA`  
Pas dispo pour les agents. 
Quand l’usager envoie un dernier message après la clôture du dossier (pour rappel l'usager a 30 jours après la clôture pour envoyer un message).
:warning: Ces messages remontent tant qu'il existe une notification non-lue pour l'utilisateur connecté sur ce suivi. Si la notification est lue, ou si elle n'existe plus, le message n'apparait pas. (note : les notifications sont supprimées au bout de 30 jours)
- Picto DSFR >  Leisure > community
- Tri : 
    - `Message le plus ancien` (de la plus ancienne à la plus récente) = tri par défaut
    - `Message le plus récent` (du plus récent au plus ancien) 

**Colonnes**
| Message reçu le | Dossier fermé le | Référence | Message envoyé par | Bouton
| :---- | :---- | :---- | :---- | :----
| Date et heure du message DD/MM/YYYY à HH:MM | Date et heure de fermeture du dossier : DD/MM/YYYY à HH:MM | Ref du dossier + nom prénom + adresse du logement | Envoyé par type Occupant ou Tiers + nom prénom de l'auteur | Bouton icône renvoyant vers le dossier

####  Messages usagers n'ayant pas eu de réponse
#####  `RT` - `SA` - `Agent` 

-   Ils regroupent 2 choses :
    -   Les dossiers où l’usager a indiqué vouloir poursuivre sa procédure
    -   Les dossiers où l’usager a répondu à une relance et n’a eu aucun message partenaire ensuite

> [!IMPORTANT]
> Règle à créer. On veut afficher : 
> - Les dossiers où il y a eu un message usager APRES une relance auto ET que ce message usager n'est suivi d'AUCUN suivi partenaire visible de l'usager +
> - Les dossiers où l'usager a indiqué vouloir poursuivre sa procédure et n'a eu aucun suivi partenaire visible de l'usager ensuite

- Picto DSFR >  System > warning
- Tri : 
    - `Message le plus ancien` (de la plus ancienne à la plus récente) = tri par défaut
    - `Message le plus récent` (du plus récent au plus ancien) 

**Colonnes**
| Message reçu il y a | Référence | Message envoyé par | Bouton
| :---- | :---- | :---- | :----
| Sous forme de label : nombre de jours (si > 365 = couleur rouge / si entre 181 et 365 jours = couleur orange / si entre 91 et 180 jours = couleur jaune / si > 90 jours = couleur verte) | Ref du dossier + nom prénom + adresse du logement | Type Occupant ou Tiers + nom prénom de l'auteur | Bouton icône renvoyant vers le dossier


### Onglet A vérifier
> [!NOTE]
> Dans le cadre de la gestion des dossiers par agent, on ajoute un label cliquable _Afficher uniquement mes dossiers_ pour tous les rôles.
> - Il est coché par défaut pour les agents
> - Il n'est pas actif par défaut pour les Admin partenaire, RT et SA
> voir #4317 pour le détail

<img width="746" height="872" alt="image" src="https://github.com/user-attachments/assets/78e05a7e-e19b-47e6-b724-934b48c428ba" />
<img width="743" height="640" alt="image" src="https://github.com/user-attachments/assets/0004c8ae-4b9f-4121-96ef-1ecd537ed27a" />


Ici on affiche les dossiers en cours, sans activité partenaire depuis au moins 60 jours, avec les paramètres suivants :
-   La dernière action ayant généré un suivi date de 60 jours ou +
-   On exclut les dossiers dans l'onglet A fermer > Dossiers avec au moins 3 relances sans réponse
-   On exclut les signalements dans l'onglet Messages usagers > Messages usagers restés sans réponse »

Pour le rôle agent : 
- on regarde l’activité du partenaire de l’utilisateur en cours et non de tous les partenaires.
- On modifie la phrase d'intro sous le titre de l'onglet pour `Consultez les dossiers en cours où vous n'avez effectué aucune action depuis au moins 60 jours. Accédez aux dossiers et effectuez les actions nécessaires à leur avancée !`

2 filtres sont disponibles :
- Commune ou code postal (auto-complétion comme la liste des signalements) = tous rôles
- Partenaires liste déroulante sélection multiple (comme sur la liste des signalements) = RT - SA

####  Dossiers sans activité partenaire
#####  `RT` - `SA`  - `Agent`
- Picto DSFR >  System > connection-lost
- Tri : 
    - `Activité la plus ancienne` (de la plus ancienne à la plus récente) = tri par défaut
    - `Activité la plus récente` (du plus récent au plus ancien) 

**Colonnes**
| Dernière activité partenaire il y a | Référence | Dernière action | Action faite par | Bouton
| :---- | :---- | :---- | :---- | :----
| Sous forme de label : nombre de jours (si > 365 = couleur rouge / si entre 181 et 365 jours = couleur orange / si entre 91 et 180 jours = couleur jaune / si entre 60 et 90 jours = couleur verte) | Ref du dossier + nom prénom + adresse du logement | Type d'action + sa date DD/MM/YYYY | Nom prénom de l'utilisateur + nom du partenaire | Bouton icône renvoyant vers le dossier



####  Dossiers en attente
#####  `RT` - `SA` 
- Picto DSFR >  System > connection-lost
- Tri : 
    - `Affectation la plus ancienne` (de la plus ancienne à la plus récente) = tri par défaut
    - `Affectation la plus récente` (du plus récent au plus ancien) 
    - `Ordre alphabétique` (A -> Z) 
    - `Ordre alphabétique` (Z -> A) 

**Colonnes**
| Référence | Nombre de partenaires en attente | Dernière affectation | Parc | Bouton
| :---- | :---- | :---- | :---- | :----
| Ref du dossier + nom prénom + adresse du logement | Nombre | Date DD/MM/YYYY à hh:mm | Sous forme de label : Privé / Public  | Bouton icône renvoyant vers le dossier




####  Adresses e-mail à vérifier
#####  `RT` - `SA` 
- Picto DSFR >  System > presse-card
- Tri : 
    - `Date la plus récente` (du plus récent au plus ancien) = tri par défaut
    - `Date la plus ancienne` (de la plus ancienne à la plus récente) 
    - `Ordre alphabétique` (A -> Z) 
    - `Ordre alphabétique` (Z -> A) 

**Colonnes**
| E-mail à vérifier | Référence | Déposé le | Dernière action | Bouton
| :---- | :---- | :---- | :---- | :----
| Sous forme de label : occupant / déclarant | Ref du dossier + nom prénom + adresse du logement | date DD/MM/YYYY | date DD/MM/YYYY par Nom prénom de l'utilisateur | Bouton icône renvoyant vers le dossier




## Onglet Activité récente

<img src="https://github.com/user-attachments/assets/778761ff-f905-4efa-957c-afab025edb78" />

###  Liste Activité récente
#### `Agent` - `Admin partenaire` - `RT` - `SA`
- Liste les 10 derniers dossiers sur laquelle une activité a été effectuée par un autre utilisateur que l'utilisateur en cours.
- Titre de l'onglet `Activité récente`
- Texte intro `Retrouvez les dossiers sur lesquels une action a été récemment effectuée.`
- Classée du plus récent au plus ancien
- Picto DSFR > Documents > Conclusion
- En dessous de la liste, on met un lien renvoyant vers la liste des signalements filtrée selon les conditions de la section
- Pas de compteur sur l'en-tête de l'onglet 

**Colonnes** 
| Action faite le | Référence | Type d'action | Action faite par | Bouton
| :---- | :---- | :---- | :---- | :---- 
|  Date DD/MM/YYYY et heure HH:MM | Référence, nom prénom et adresse du dossier + Statut du signalement avec pastille | type d'action | Nom prénom de l'utilisateur + nom du partenaire | Bouton icône renvoyant vers le dossier