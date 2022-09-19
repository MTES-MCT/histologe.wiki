# Listing des signalements 
Dans le listing des signalements, l'admin a les mêmes infos que l'entreprise, ainsi que des options de recherche et actions supplémentaires qui sont détaillées dans cette page.

**Accès : **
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
