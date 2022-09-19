# Listing des signalements 
Dans le listing des signalements, l'admin a les mêmes infos que l'entreprise, ainsi que des options de recherche et actions supplémentaires qui sont détaillées dans cette page.

**Accès :**
- En cliquant sur l'item "signalements" dans le menu
- En cliquant sur le widget dans le dashboard

### Recherche
Ci-dessous la liste des champs de recherche disponible, par rôle.

| Champ | Type | Entreprise | Admin
| :--- | :--- | :---: | :---: 
| Recherche sur le nom de l'occupant, l'ID du signalement | Saisie libre | O | O
| Recherche sur nom de la commune et CP | Autocomplete | O | O
| Niveau d'infestation | Dropdown | O | O
| Nom de l'entreprise | Dropdwon | N | O

### Résultats (tableau)
Concernant les résultats de recherche, on affiche : 
- Nombre de résultats trouvés
- Résultats sous forme de tableau classés par ID (dernier créé en premier)
- 10 résultats par page puis pagination

Dans le tableau, les info suivantes sont dispo. Sauf mention contraire, elles sont affichés pour tous les rôles : 
- ID
- Date de création du signalement
- Type d'intervention sous forme de label (traitement, diagnostic, les deux)
- Date de l'intervention
- Niveau d'infestation sous forme de label -> chaque niveau a sa couleur
  - 0 : couleur success #18753C
  - 1 : couleur secondaire #E4794A
  - 2 : couleur warning #B34000
  - 3 : couleur error #CE0500
  - 4 : couleur gris texte #161616
- Adresse : CP et commune 
- Entreprise (nom de l'entreprise) -> **Uniquement pour les admin**


Des actions sont disponibles dans la dernière colonne du tableau : 
- Afficher le signalement (icône flèche)
- Archiver le signalement -> **Uniquement pour les admin**

### Ressources
- [Voir la maquette Admin🔗 ](https://xd.adobe.com/view/2b4d3ce7-960a-41ba-b226-bbcd83297f51-7e1e/screen/2643b2c0-bc4a-4a6a-93a3-aa55eea7da77)
- [Voir la maquette Entreprise🔗 ](https://xd.adobe.com/view/e8dc7a51-ae64-49a3-bda8-9ea816c79fe5-bd8f/screen/7ffad580-8440-4bb1-9296-6bda9a193e7c)
- [Voir la microcopie 💬 ](https://docs.google.com/spreadsheets/d/1JeIJb1PKFHyAH6LIBxsH0HvYsGFw8KjN/edit#gid=344031466)

_____

# Créer un signalement

### Prérequis
Avoir un compte entreprise OU admin actif sur la plateforme
NB : l'admin aura un champ supplémentaire à renseigner

### User flow
1. J'accède au listing des signalements
2. Je clique sur le bouton "créer un signalement"
  a. Clic que le bouton "créer un signalement" sur le dashboard
3. Accès au formulaire
4. Je remplis l'onglet Logement : les infos sont obligatoires sauf mention contraire
5. Je clique sur "suivant"
6. Accès à l'onglet Intervention
7. Je sélectionne le type d'intervention -> en fonction du type d'intervention, on ne me propose pas de renseigner les mêmes champs
8. Je remplis les champs affichés : ils sont obligatoires sauf mention contraire
9. Je clique sur le bouton "valider"

#### Champs logement
- Adresse du logement (adresse, CP, commune) : autocomplete
- Type de logement (appartement / maison) : dropdown
  - Si immeuble : localisation de l'infestation (logement ou parties communes) : dropdown
- Construit avant 1949 (oui, non, non renseigné) : bouton radio
- Nom de l'occupant
- Prénom de l'occupant
- Téléphone de l'occupant : facultatif
- Email de l'occupant : facultatif

#### Champs intervention
- Type d'intervention (diagnostic / traitement / les deux) : dropdown

_Tout type d'intervention : _
- Date intervention
- Nom de l'agent qui est intervenu : dropdown avec les employés de l'entreprise créés sur le BO
- Niveau d'infestation (cf. MTES-MCT/histologe#18 )
- Nb pièces traitées
- Délai entre les interventions (en jours)
- Prix facturé

_Si intervention "diagnostic" OU "les deux", on ajoute : _
- Type de diagnostic : visuel / canin

_Si intervention "traitement" OU "les deux", on ajoute : _
- Type de traitement : vapeur / froid / tente chauffante / aspiration / biocide
  - Si biocide : nom du biocide utilisé
- Visite post traitement (O / N)
- Date visite post traitement


#### Champ supplémentaire Admin
Dans l'étape intervention, l'admin a un champ supplémentaire "Entreprise" = dropdown avec les entreprises créées dans la plateforme.

### Conséquences
- Création du signalement
- Redirection vers le listing des signalements
- Success message

### Ressources
- [Voir la maquette 🔗 ](https://xd.adobe.com/view/e8dc7a51-ae64-49a3-bda8-9ea816c79fe5-bd8f/screen/84cf06be-110d-4962-9f3a-a3eadd512eb1)
- [Voir la microcopie 💬 ](https://docs.google.com/spreadsheets/d/1JeIJb1PKFHyAH6LIBxsH0HvYsGFw8KjN/edit#gid=344031466)

_____

# Fiche signalement
La fiche signalement contient toutes les informations d'un signalement et permet à l'utilisateur de les modifier.
Les informations affichés sont détaillées ci-dessous.

### En-tête
- Signalement [id]
- Label avec le niveau d'infestation
- Date de création du signalement
- Date d'intervention

### Onglet intervention
Titre + labels avec le type d'intervention
Si type d'intervention = les deux, on affiche 2 labels (diagnostic + traitement)

Deux cartes modifiable : voir le [ticket #13](/MTES-MCT/histologe/issues/13)

#### Photos de la situation
- Par défaut : aucune photo avec un message d'info
- Pour chaque photo, 2 actions possibles : visualiser & supprimer

### Onglet logement
Deux cartes modifiables : voir le [ticket #13](/MTES-MCT/histologe/issues/13)

### Onglet document
Détails dans le [ticket #12](/MTES-MCT/histologe/issues/12)
