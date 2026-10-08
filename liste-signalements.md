# Liste des signalements & suppression

## Sommaire
- [Intro](/MTES-MCT/histologe/wiki/liste-signalements#intro)
- [Filtres](/MTES-MCT/histologe/wiki/liste-signalements#filtres)
- [Recherches sauvegardées](/MTES-MCT/histologe/wiki/liste-signalements#recherches-sauvegardées)
- [Liste des signalements](/MTES-MCT/histologe/wiki/liste-signalements#liste-des-signalements)
- [Supprimer un signalement](/MTES-MCT/histologe/wiki/liste-signalements#supprimer-un-signalement) 

## Intro
Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle agent ou supérieur

La liste des partenaires est accessible depuis le BO (/bo/partenaires) via le menu **Signalements > Liste** ou depuis le tableau de bord en cliquant sur les cartes.

Elle reprend la liste des signalements : 
- Pour les agents et admin partenaire : tous les signalements du partenaire 
- Pour les responsables territoire : tous les signalements de son territoire
- Pour les super admin : tous les signalements de tous les territoires

## Filtres
Différents filtres sont disponibles en fonction des rôles. Un rôle supérieur aura accès aux filtres des rôles inférieurs.     

### Filtres affichés par défaut
Pour tous les rôles, une étiquette cliquable est disponible en haut de page pour filtrer les résultats : 
- Afficher uniquement mes dossiers
     -  Par défaut : Tous les signalements sont affichés
     -  Si actif :  Seuls les signalements dans lequel l'utilisateur en cours est intervenu sont affichés
- Afficher les signalements importés
    - Par défaut : seuls les signalements déposés sur la plateforme sont affichés 
    - Si actif : on affiche également les signalements importés
    - NB : Ne pas afficher l'étiquette s'il n'y a pas de signalements importés sur le territoire


![image](https://user-images.githubusercontent.com/97226289/233974562-9ba67933-b271-4ded-9fc0-c771ef0ee47c.png)

| Champ | Description | Options | Rôles
| :--- | :--- |  :--- | :---:
| Territoire | Liste des territoires n° dpt + nom | Croissant (numéro de dpt) | Super Admin
| Recherche | champ recherche libre <br/> Placeholder : `Taper un nom, référence ou email` | recherche sur le nom de l'occupant ou du tiers déclarant / L'email de l'occupant ou du tiers / La référence du signalement | Tous
| Statut | Filtre sur statut du signalement | Nouveau / En cours / Fermé / Refusé | Tous (Pour les agents et admin partenaire : on se base sur le statut des affectations)
| Commune ou code postal | Recherche avec suggestion par nom de commune, nom d'EPCI ou CP <br/> Placeholder : `Commune ou code postal` <br/> Pour le SA, les options se mettent à jour lorsqu'on sélectionne un territoire | ordre alphabétique | Tous
| EPCI | Recherche avec suggestion par nom d'EPCI <br/> Placeholder : `EPCI` <br/> Pour le SA, les options se mettent à jour lorsqu'on sélectionne un territoire | ordre alphabétique | Tous

### Filtres "plus d'options" 
Plus de filtres sont disponibles en cliquant sur le bouton "plus d'options de recherche".    
![image](https://user-images.githubusercontent.com/97226289/233974646-6a87e899-84a8-4962-9c5e-96b56e22b109.png)
 
Lorsqu'un filtre est actif, son contenu est affiché en étiquettes à côté du bouton "Masquer les options" afin de guider l'utilisateur.     
Si l'utilisateur clique sur "Masquer les options" alors que des filtres sont actifs, les étiquettes restent visibles.
![image](https://user-images.githubusercontent.com/97226289/233974835-03f8d41a-8ec6-42e9-b611-b967ded596da.png)

Les filtres sont cumulatifs : si on sélectionne deux filtres par exemple, les deux sont actifs.    
Exemple : 
- je suis responsable de territoire
- je sélectionne un partenaire dans le filtre `Partenaires affectés`
- je sélectionne également "En attente" dans le filtre `Statut de l'affectation`
--> Résultat attendu : liste de signalements avec l'affectation "en attente" pour le partenaire sélectionné

Un bouton "Réinitialiser les filtres" permet de réinitialiser la recherche.

| Champ | Description | Options | Rôles
| :--- | :--- |  :--- | :---:
| Etiquettes | la liste des étiquettes disponibles pour les signalements -> Pour le SA, les options se mettent à jour lorsqu'on sélectionne un territoire | ordre alphabétique + sélection multiple | Tous
| Date de dépôt | Date de dépôt du signalement | Date picker, possible de sélectionner une plage de dates | Tous
| Procédure estimée | permet de filtrer sur la préqualification de procédure calculée depuis la criticité | Non décence/RSD / Non décence énergétique / Manquement à la salubrité / Insalubrité / Danger occupant | Tous
| Partenaires affectés | la liste des partenaires actifs du territoire -> Pour le SA, les options se mettent à jour lorsqu'on sélectionne un territoire | ordre alphabétique + sélection multiple. Ajouter une option "aucun" au début pour afficher les signalements sans affectation | Tous
| Statut de la visite | Filtre en fonction du statut de la visite | Non planifiée / Planifiée / Conclusion à renseigner / Terminée | Tous
| Situation observée | permet de filtrer sur la procédure renseignée après la visite | Non décence/RSD / Non décence énergétique / Manquement à la salubrité / Insalubrité / Danger occupant | Tous
| Type de dernier suivi | Filtre sur le type du dernier suivi | Partenaire / Usager / Automatique | Tous
| Date du dernier suivi | Date du dernier suivi | Date picker, possible de sélectionner une plage de dates | Tous
| Statut de l'affectation  | Filtre sur le statut des affectations partenaire | Accepté / En attente / Clôturé par au moins un partenaire / Clôturé par tous les partenaires / Refusé | Resp. territoire & SA
| Déclarant |  Filtre sur le type de déclarant | Occupant / Bailleur occupant / Tiers bailleur / Tiers particulier / Tiers professionnel / Service de secours | Tous
| Nature du parc | Si le logement est un logement social ou non | Public / Privé / Non renseigné | Tous
| Bailleur social | Filtre sur les bailleurs sociaux du territoire | Liste déroulante par ordre alphabétique, préfiltrée sur le territoire (sauf pour le SA | Tous
| Allocataire | Filtre si l'occupant est bénéficiaire de la CAF ou MSA | Non / CAF / MSA / Non renseigné | Tous
| Enfants de - 6 ans | / | Oui / Non / Non renseigné | Tous
| Type de situation | Filtre sur la situation de l'occupant  | Attente relogement / Bail en cours / Préavis de départ | Tous
| Occupation du logement | Filtre sur la situation du logement | Tous / Logement vacant / Logement occupé / Logement occupé : propriétaire occupant / Logement occupé : locataire / Non renseigné | Tous
| Zones | Filtre sur les zones | La liste des zones disponibles dans la sélection | Tous
| Motif de clôture | Filtre sur les motifs de clôture | Tous les motifs de clôture possibles | Tous
| Provenance | Filtre sur la provenance du signalement | Tous / Formulaire usager (v1, actuel et import) / Formulaire pro (BO, API et Service Secours) / Formulaire usager v1 / Formulaire usager actuel / Formulaire pro BO / API / Import / Formulaire service secours | SA

----

## Recherches sauvegardées
Comme on le voit, il y a beaucoup de filtres. Pour faciliter l'utilisation, les utilisateurs ont la possibilité d'enregistrer jusqu'à 50 recherches combinant différents filtres.
<img width="654" height="357" alt="image" src="https://github.com/user-attachments/assets/3291918f-ea64-449a-ab07-83fe95888e43" />

Un bouton "Sauvegarder ma recherche" permet de sauvegarder la recherche actuelle et de lui donner un nom.
<img width="840" height="511" alt="image" src="https://github.com/user-attachments/assets/0a398bba-5fbf-4218-97c7-75d5db42d7f3" />

Les recherches sauvegardées apparaissent dans une liste en haut à droite de la liste de signalements.
Un bouton paramètres permet de renommer ou de supprimer certaines recherches :
<img width="818" height="723" alt="image" src="https://github.com/user-attachments/assets/21117599-ff77-445a-89cf-27731baaeac4" />

## Liste des signalements
On affiche le nombre de signalements trouvés avec la recherche.    
On affiche 25 signalements sur la page. Une pagination en bas de page permet d'accéder aux signalements suivants.     
Un bouton "Exporter les résultats" permet d'exporter la liste des signalements filtrés en .CSV
 
### Tri
Les résultats peuvent être triés selon différents critères, à choisir dans une liste déroulante : 
- Ordre décroissant : par défaut, les signalements sont affichés par référence en ordre décroissant
- Ordre croissant : par référence, en ordre croissant
- Ordre alphabétique (A -> Z) : par ordre alphabétique sur le nom de l'occupant
- Ordre alphabétique inversé (Z -> A) : sur le nom de l'occupant, en commençant par la fin de l'alphabet
- Suivi le plus récent : par date de dernier suivi, du plus récent au plus ancien
- Suivi le plus ancien : par date de dernier suivi, du plus ancien du plus récent

### Cartes
Les résultats sont affichés sous forme de carte. Chaque carte contient différent types d'info et de boutons d'action, en fonction du rôle de l'utilisateur.

![image](https://github.com/MTES-MCT/histologe/assets/97226289/3544a7b4-ff62-4610-9330-6e54d3cfb3b9)
*Carte version Agent*

![image](https://github.com/MTES-MCT/histologe/assets/97226289/817496ef-b0e3-418c-ad0a-20f4d203b3f1)
*Carte version Resp. territoire et SA*

| Info | Type | Rôle | Commentaire
| :--- | :--- | :---: | :---
| Référence du signalement | Texte | Tous | /
| Nom et prénom de l'occupant | Texte | Tous | Le nom de famille est en uppercase
| Adresse postale du logement | Texte | Corps | Tous
| Date de dépôt du signalement | Texte | Tous | Précédé de la mention `Dossier déposé le :`
| Type de déclarant | Texte | Tous | Précédé de `Déclarant :`
| Statut du signalement | Badge | Tous | Pour les agents et admin partenaire, le statut correspond à celui de l'affectation. Pour les RT / SA, il s'agit du statut du signalement.
| Procédure(s) suspectée(s) | Badges | Tous | /
| Partenaires affectés | Texte ou Badges | Tous | Pour les agents : texte. Pour les RT / SA : badges. La couleur du badge change en fonction du statut de l'affectation.
| Dernier suivi : nom du partenaire ou type de suivi et date | Texte | Corps | Tous
| Accéder au dossier | Bouton | Tous | Renvoie vers la page du signalement
| Supprimer le signalement | Bouton | RT & SA | Déclenche la popup de confirmation

## Supprimer un signalement

### Conditions
- Avoir le rôle RT ou supérieur
- Avoir un compte actif sur la plateforme
- Le signalement doit avoir le statut `clôturé` ou `refusé`
➡ Pour les autres signalements (nouveaux / en cours) le bouton "supprimer" est désactivé

### User flow
1. Accéder à la liste de signalement
2. Clic sur le bouton "supprimer le signalement"
3. Ouverture de la modale de suppression
4. Clic sur "Oui, supprimer"

#### Modale de suppression
- Titre : `Supprimer le signalement {{reference}}`
- Message warning : `Attention, la suppression d'un signalement est définitive. Assurez-vous de la nécessité de supprimer le signalement avant de le faire !`
- Texte : `Vous êtes sur le point de supprimer le signalement {{reference}} de {{fullname occupant}}. Une fois le signalement supprimé :` 
    - `Le signalement sera supprimé, **il ne sera plus accessible dans Histologe**.`
    - `Vous ne pourrez plus assurer le suivi du dossier.`
    - `Les partenaires ne pourront plus être affectés et les affectations en cours seront supprimées.`
    - `L'usager ne pourra plus accéder au suivi de son signalement.`
`Voulez-vous vraiment supprimer ce signalement ?`
- Zone d'action avec 2 boutons : `Oui, supprimer` et `Non, annuler` 

### Conséquences
- Retour sur la liste des signalements avec le success message `Le signalement a bien été supprimé.`
- Le signalement est archivé
- Le signalement n'apparaît plus dans la liste des signalements
- Les affectations en cours sont supprimées
- Les notifications liées au signalement sont supprimées
- La page de suivi est toujours accessible pour l'usager (-> mode lecture, sans action possible de l'usager)
- Si motif de clôture ou de refus du signalement est `Doublon`, on affiche le formulaire pour récupérer son lien de suivi avec le titre `Vous avez déposé un autre signalement ?` et le texte `Pour recevoir le lien vers la page de suivi de votre signalement, remplissez les champs ci-dessous. Un e-mail avec le lien vers votre page de suivi vous sera alors envoyé.` avec les champs adresse email et adresse du logement 

![Image](https://github.com/user-attachments/assets/12128737-6306-4455-ad88-8eda3a709b8f)


## Sauvegarder des recherches

Retour récurrent : pouvoir sauvegarder des filtres sur la liste de signalements
Les RT font souvent la même requête et ils aimeraient pouvoir la sauvegarder pour se simplifier le travail

Fonctionnalité dispo pour tous les rôles.
On peut sauvegarder jusqu'à 5 recherches.

Un bouton "Sauvegarder ma recherche" est disponible à côté du bouton "Réinitialiser"
![image](https://github.com/user-attachments/assets/7fec4d60-4713-484a-8e3f-244116002ee3)

Quand on clique dessus, une modale s'ouvre avec les filtres sélectionnés récapitulés, et l'utilisateur peut donner un nom à sa recherche : 
![image](https://github.com/user-attachments/assets/618457b1-dbcc-44ae-a0cc-189a5877ec4c)

Une liste déroulante permet de sélectionner une des recherches sauvegardées : 
![image](https://github.com/user-attachments/assets/92d5e491-0cd3-4375-8e02-71077153afb6)

Un bouton de paramétrage permet de renommer ou de supprimer une recherche : 
![image](https://github.com/user-attachments/assets/142dae0c-1de0-4af9-914b-6a6edaa66945)
