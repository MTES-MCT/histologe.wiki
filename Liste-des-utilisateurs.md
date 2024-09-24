# Liste des utilisateurs
Le prototype est dispo [sur ce lien](https://xd.adobe.com/view/463b6c97-cf0a-4ec1-bd3b-7dbcf91268a0-1368/)

## Liste des utilisateurs
**Prérequis** :
-   Avoir un compte actif sur la plateforme
-   Avoir le rôle Responsable de territoire ou supérieur

La liste des utilisateurs est accessible depuis le BO (/bo/utilisateurs) via le menu  **Outils admin > Utilisateurs**. Elle reprend la liste des partenaires :
-   Pour les responsables territoire : tous les utilisateurs non archivés de son territoire
-   Pour les super admin : tous les utilisateurs non archivés de tous les territoires 

**Info**
- balise title : `Liste des utilisateurs - Histologe`
- Fil d'ariane : Accueil > Outils admin > Utilisateurs
- Titre de la page : `Liste des utilisateurs`    
- Texte : `La liste des agents ayant un compte sur Histologe. Vous pouvez filtrer les utilisateurs et exporter la liste.`

### Filtres
| Champ | Type de champ | Valeur par défaut | Resp. territoire | SA
| :--- | :---- | :---- | :---- | :---:
| Utilisateur | Saisie libre : recherche sur le nom, prénom & email du user| Vide (affiche tout) / Placeholder `Taper le nom ou l'email d'un utilisateur` | Oui | Oui
| Territoire | Dropdown liste des territoires classés par numéro de département -> sélection unique | Tous les territoires | Non | Oui
| Partenaire | Dropdown liste des partenaires classés par ordre alphabétique -> sélection multiple | Tous les partenaires | Oui | Oui
| Statut du compte | Dropdown sur le statut des comptes : Tous / Activé / Non activé | Tous | Oui | Oui
| Rôle | Dropdown sur le rôle des comptes : Tous / Agent / Admin. partenaire / Resp. territoire / Super Admin | Tous | Oui, sans l'option SA | Oui, avec l'option SA
 
Un lien `Réinitialiser les résultats` est dispo à la suite des champs de recherche.

![image](https://github.com/user-attachments/assets/cfe6f636-1639-45be-ab53-2d5bf15e49b3)


### Résultats (tableau)
- Affichés sous forme de tableau
- Tri par défaut : nom de l'utilisateur par ordre alphabétique
- 25 lignes puis pagination

Nombre de résultats affichés au dessus du tableau : _{nombre} utilisateurs_

| Champ | Type de champ | Tri | Resp. territoire | SA 
| :---- | :--- | :--- | :---: | :---: 
| Territoire | numéro + nom du territoire | Par ordre alphabétique | Non | Oui
| Utilisateur| Nom et prénom du user | Par ordre alphabétique | Oui | Oui
| Email | adresse email user | Par ordre alphabétique | Oui | Oui
| Partenaire | Nom du partenaire de l'utilisateur | Par ordre alphabétique | Oui | Oui
| Statut du compte | Statut du compte, sous forme de label -> Activé (label succes) / Non activé (label error) | Non | Oui | Oui
| Dernière connexion | Date de dernière connexion | Oui | Oui
| Rôle | Agent, admin partenaire, resp. territoire ou SA | Oui | Oui

![image](https://github.com/user-attachments/assets/1f46cfe0-2fbe-4f5a-84a4-1aab635c86f1)


## Exporter la liste des utilisateurs

### User flow
1.  J'accède à la liste des utilisateurs
2.  J'applique (ou non) des filtres
3.  Je clique sur le bouton "Exporter les résultats"
4.  J'accède à la page d'export
5.  Je sélectionne le format du fichier
7.  Je clique sur "Exporter le fichier"

### Conséquences
-   Retour à la liste des utilisateurs avec les filtres actifs
-   Affichage d'un message success :  `L'export a bien été envoyé par e-mail à l'adresse suivante : {{email user}}. Il arrivera d'ici quelques minutes. N'oubliez pas de consulter vos courriers indésirables (spam) !`
-   Le fichier est généré
-   Le fichier est envoyé par mail sur l'adresse mail du user actif.

**NB**  : Le nom du fichier est construit sous la forme  `utilisateurs-histologe-DDMMYYY-HHMM`

![image](https://github.com/user-attachments/assets/a896b899-af04-470c-866d-86c1edff16e4)


### Détails de la page
La page contient :
-   Un fil d'ariane
-   La liste des filtres actifs sous forme de tag non cliquable. Si aucun filtre actif, on affiche la mention  `Aucun filtre actif.`
-   Des boutons radio riches pour choisir le format du fichier
-   Un message warning pour rappeler au user que les informations ne doivent pas être partagées  `Les informations contenues dans ce fichier ne doivent en aucun cas être partagées en dehors de vos services.`
- Les colonnes contenues par défaut dans le fichier sous forme de liste. Le texte est celui ci-après dans le tableau.

### Détails du fichier
La colonne `Détails` est utilisée pour la liste des colonnes.
Les colonnes sont affichées dans l'ordre du tableau ci-dessous dans le fichier.

| Nom de la colonne | Détails | Obligatoire | Commentaire |
| :---- | :--- | :---: | :---
| ID | l'identifiant du compte | Oui | 
| Territoire | Num + nom dpt | Oui (SA) | Pas affiché pour le RT, ni dans la page export
| Email | l'adresse email du compte | Oui | 
| Nom | le nom de l'agent | Oui |
| Prénom | le prénom de l'agent | Oui |
| Partenaire | le nom du partenaire auquel l'agent appartient | Oui |
| Date de création | la date de création du compte | Oui | format DD/MM/YYYY
| Statut | le statut du compte (s'il est activé ou non) | Oui | Activé / Non activé
| Dernière connexion | la date de dernière connexion au compte | oui | format DD/MM/YYYY
| Rôle | s'il s'agit d'un compte agent, admin partenaire ou responsable de territoire | Oui | Dans le fichier on affiche `Agent` / `Admin. Partenaire` / `Resp. territoire` / `Super Admin.`