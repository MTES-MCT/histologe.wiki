# Liste des entreprises

### Prérequis
Avoir un compte Admin actif sur la plateforme 

- [Voir la maquette 🔗 ](https://xd.adobe.com/view/2b4d3ce7-960a-41ba-b226-bbcd83297f51-7e1e/screen/c1f8b06d-a5c6-43bf-b165-bb52399c70ee)
- [Voir la microcopie 💬 ](https://docs.google.com/spreadsheets/d/1JeIJb1PKFHyAH6LIBxsH0HvYsGFw8KjN/edit#gid=344031466)

### Accès
- En cliquant sur l'item "Entreprises" dans le menu
- En cliquant sur le widget dans le dashboard

### Recherche
- Champ recherche libre (sur nom, ID, etc.)
- Dropdown statut (Toutes / Autorisées / Bloquées)

### Résultats (tableau)
- Nombre de résultats trouvés
- Résultats sous forme de tableau classés par ID (ordre croissant)
- 10 résultats par page puis pagination

#### Infos du tableau
- Pastille de couleur pour le statut
  - Autorisée : couleur success #18753C
  - Bloquée : couleur warning #B34000
- Nom de l'entreprise
- Numéro SIRET
- Numéro Label
- Nb d'employés sous forme de pastille (correspond au nb de fiches employé dans l'entreprise)
- Territoires d'intervention : numéros des départements

#### Actions du tableau
- Afficher l'entreprise : bouton bleu icone flèche
- Si statut autorisée : bloquer l'entreprise : bouton orange icône croix
- Si statut bloquée : débloquer l'entreprise : bouton vert icône check
- Supprimer l'entreprise : bouton rouge icône poubelle

_____

# Créer une entreprise
Une entreprise = création d'un compte dans le BO.
- [Voir maquette 🔗](https://xd.adobe.com/view/2b4d3ce7-960a-41ba-b226-bbcd83297f51-7e1e/screen/c1f8b06d-a5c6-43bf-b165-bb52399c70ee/)
- [Voir la microcopie 💬 ](https://docs.google.com/spreadsheets/d/1JeIJb1PKFHyAH6LIBxsH0HvYsGFw8KjN/edit#gid=344031466)
- [Modèle email activation compte](https://my.sendinblue.com/camp/template/24/message-setup)

### Prérequis
Avoir un compte admin actif sur la plateforme

### User flow
1. Je clique sur le bouton "créer une entreprise" sur le dashboard 
  a. J'accède à la page entreprise
4. Je clique sur le bouton "créer une entreprise"
5. Je remplis les champs demandés dans la side modale 
    - Nom / raison sociale
    - Numéro SIRET
    - Téléphone
    - Numéro de label
    - Email
    - Territoires d'intervention
**NB : les champs sont obligatoires sauf mention contraire**
6. Clic sur "valider"

#### Conséquences
- Success message
- Création de l'entreprise (visible dans le listing entreprise)
- Envoi d'un email d'activation au compte entreprise

_____

# Editer une entreprise
Une entreprise peut modifier ses propres informations
Un admin peut modifier toutes les entreprises.

- [Voir maquette 🔗 ](https://xd.adobe.com/view/e8dc7a51-ae64-49a3-bda8-9ea816c79fe5-bd8f/screen/4a1b6e57-a925-4003-90aa-7aa96f69495f)
- [Voir la microcopie 💬 ](https://docs.google.com/spreadsheets/d/1JeIJb1PKFHyAH6LIBxsH0HvYsGFw8KjN/edit#gid=344031466)
- [Modèle email activation compte](https://my.sendinblue.com/camp/template/24/message-setup)

### Prérequis
Avoir un compte entreprise OU admin actif sur la plateforme

### User flow entreprise
1. J'accède à la page entreprise
4. Je clique sur le bouton "edition"
5. Je remplis les champs demandés dans la side modale 
**NB : message warning sous le champ email pour prévenir qu'il faudra valider la nouvelle adresse email pour continuer à accéder au BO**
6. Clic sur "valider"

#### Conséquences
- Déconnexion
- Redirection vers page de login avec success message
- Modification des info entreprise
- Envoi d'un email d'activation au compte entreprise si modification email

### User flow admin
1. J'accède à la liste des entreprises
2. Je clique sur le bouton "edition" dans la liste des entreprises
3. Je modifie les champs dans la side modale 
**NB : message warning sous le champ email pour prévenir qu'il faudra valider la nouvelle adresse email pour continuer à accéder au BO**
4. Clic sur "valider"

#### Conséquences
- Success message
- Modification des info entreprise
- Envoi d'un email d'activation au compte entreprise si modification email