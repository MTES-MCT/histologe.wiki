# Exporter la liste des signalements

## Intro
Prérequis : 
- Avoir un compte actif sur la plateforme
- Avoir le rôle agent ou supérieur

## User flow
1. J'accède à la liste des signalements
2. J'applique (ou non) des filtres
3. Je clique sur le bouton "Exporter les résultats"
4. J'accède à la page d'export
5. Je sélectionne le format du fichier
6. Je sélectionne les colonnes que je souhaite exporter (les colonnes les plus importantes sont présélectionnées)
7. Je clique sur "Exporter le fichier"

### Conséquences
- La page d'export est actualisée, les colonnes sélectionnées par l'utilisateur sont sauvegardées
- Affichage d'un message success : `L'export vous sera envoyé par e-mail à l'adresse suivante : {{email user}}. Il arrivera d'ici quelques minutes. N'oubliez pas de consulter vos courriers indésirables (spam) !`
- Le fichier est généré avec les colonnes sélectionnées. 
**Les colonnes non sélectionnées n'apparaissent pas dans le fichier**.
- Le fichier est envoyé par mail sur l'adresse mail du user actif. 
- Si aucun format n'est sélectionné, ou aucune colonne sélectionnée, affichage d'un message d'erreur, les colonnes sélectionnées par l'utilisateur sont sauvegardées

**NB** : Le nom du fichier est construit sous la forme `export-histologe-{idUser}-{DDMMYYY}-{HHMMSS}-{UUID}`

### Détails de la page
Le [prototype](https://xd.adobe.com/view/b150fb06-84a3-4aa6-a9f0-943c15282a10-e403/screen/cc98a63d-72ef-474e-a00e-98ef74cc4a6e/) est dispo en ligne.

La page contient : 
- Un fil d'ariane 
- La liste des filtres actifs sous forme de tag non cliquable. Si aucun filtre actif, on affiche la mention `Aucun filtre actif.`
- Des boutons radio riches pour choisir le format du fichier
- Un message warning pour rappeler au user que les informations ne doivent pas être partagées en dehors des services compétents `Les informations contenues dans ce fichier ne doivent en aucun cas être partagées en dehors des services compétents à traiter le dossier.`
- Un tableau avec case à cocher contenant la liste de toutes les colonnes que le user peut ajouter à son fichier, avec les colonnes les plus importantes pré-sélectionnées par défaut.
Dans l'en-tête, une case à cocher permet de sélectionner toutes les lignes du tableau d'un coup.

### Détails du fichier
Les colonnes sont affichées dans l'ordre du tableau ci-dessous dans le fichier.

| Nom de la colonne | Détails | Présélectionnée | Commentaire
| :--- | :--- | :---: | :---
| Référence | la référence du signalement | Oui | Ex. 2024-1365
| Déposé le | la date de dépôt du signalement | Oui | format DD/MM/YYYY
| Statut | le statut du signalement (nouveau, en cours, fermé) | Oui |
| Description | le message laissé par l'usager au dépôt du signalement, décrivant la situation | Oui | Echapper le texte
| Type déclarant | le type de déclarant (occupant, tiers, propriétaire occupant, services de secours...) |  Oui | Valeurs possibles : occupant / tiers / propriétaire occupant / tiers particulier / tiers pro / services de secours
| Nom occupant | le nom de l'occupant du logement |  Oui | 
| Prénom occupant | le prénom de l'occupant du logement |  Oui | 
| Tél. occupant | le numéro de téléphone de l'occupant |  Oui | Format +33606060606
| Téléphone sec. | Numéro de téléphone secondaire de l'occupant du logement |  Non | Format +33606060606
| E-mail occupant | l'adresse email de l'occupant | Oui | 
| Adresse | l'adresse postale du logement | Oui | 
| Code postal | le code postal du logement | Oui |
| Commune | la commune du logement | Oui |
| Code INSEE | Le code INSEE de la commune du signalement | Non |
| EPCI | L'EPCI auquel appartient la commune du logement  | Non |
| Etage | L'étage du logement | Non |
| Escalier | Le numéro d'escalier du logement | Non |
| Appartement | Le numéro d'appartement du logement | Non |
| Complément | Le complément d'adresse du logement | Non |
| Type occupant  | Le type d'occupant du logement (locataire, propriétaire)  | Non |
| Situations | les catégories de désordres présents dans le logement | Oui | Séparées par un / + Echapper le texte
| Désordres | le détail des désordres présents dans le logement | Oui | Séparées par un / + Echapper le texte
| Criticité au dépôt | Score de criticité calculé automatiquement au dépôt du signalement | Non |
| Début des désordres  | Début des désordres  | Non | 
| Etiquettes | Les étiquettes ajoutées au signalement | Non
| Photos | Le nom des fichiers photo ajoutés au signalement | Non
| Documents | Le nom des documents ajoutés au signalement | Non
| Nom bailleur | Le nom du bailleur du logement | Non
| Prénom bailleur | Le prénom du bailleur du logement | Non
| Dénomination bailleur | La dénomination du bailleur du logement | Non
| Adresse bailleur | L'adresse postale du bailleur du logement | Non
| Code postal bailleur | Le code postal du bailleur du logement | Non
| Ville bailleur | La commune du bailleur du logement | Non
| Tél. bailleur | Le numéro de téléphone secondaire du bailleur du logement | Non
| Tél. sec. bailleur | Le numéro de téléphone secondaire du bailleur du logement | Non
| E-mail bailleur | L'adresse e-mail du bailleur du logement  | Non
| Propriétaire averti | Si le propriétaire a été averti ou non de la situation | Non
| Date d'information du propriétaire | A quelle date le propriétaire a été averti de la situation | Non
| Moyen d'information du propriétaire | Par quel moyen le propriétaire a été averti de la situation | Non
| Nb. personnes | Le nombre de personnes occupant le logement  | Non | Pour les anciens signalements, il faut faire l'addition `nbAdultes + nbEnfantsM6 + nbEnfantsP6`
| Nb. enfants | Le nombre d'enfants occupant le logement   | Non | 
| Enfants - 6 ans | Si oui ou non il y a des enfants de - de 6 ans dans le logement | Non | Pour ancien signalement : si on a un chiffre différent de 0 pour `nbEnfantsM6`, on affiche `Oui`
| Autre situation de vulnérabilité  | Autre situation de vulnérabilité à mentionner | Non |
| Allocataire | si l'occupant du logement est allocataire ou non | Oui |
| Numéro allocataire | Le numéro d'allocataire de l'occupant | Non
| Nature du logement | La nature du logement (maison, appartement, autre) | Non
| Autres occupants désordres | Autres occupants de l’immeuble ayant rencontré des désordres | Non
| Superficie | La superficie du logement en m² | Non | Chiffres
| Logement social | S'il s'agit d'un logement social ou non | Oui |
| Préavis de départ | Si le foyer a déposé un préavis de départ ou non | Non
| Demande de relogement | Si le foyer a fait une demande de relogement | Non
| Déclarant tiers | si le signalement a été déposé par un tiers ou non | Non
| Nom tiers | Le nom du tiers déclarant | Non
| Matricule tiers | Le matricule du tiers déclarant | Non
| E-mail tiers | L'adresse e-mail du tiers déclarant | Non | 
| Structure tiers | La structure du tiers déclarant | Non
| Lien tiers occupant | Le lien du tiers déclarant avec l'occupant (voisin, proche, pro...) | Non | Intégrer notamment la mention `travailleur social` si la case est cochée
| Nombre de visites | Le nombre de visites renseignées pour le signalement | Non | 
| Date de la dernière visite | La date de visite du logement | Non | Format DD/MM/YYYY
| Occupant présent dernière visite | Si l'occupant était présent pendant la visite ou non | Non
| Statut de la dernière visite | Le statut de la visite (planifiée, terminée, à planifier...)  | Non
| Ccl. de la dernière visite | La conclusion de la visite (procédures constatées) | Non
| Comm. de la dernière visite | Le commentaire laissé par l'opérateur, suite à la visite  | Non
| Dernière MAJ le | La date de la dernière mise à jour du signalement | Non | format DD/MM/YYYY
| Fermé le | La date de clôture du signalement | Non | format DD/MM/YYYY
| Motif de clôture | Le motif de clôture du signalement  | Non
| Commentaire de clôture | Le commentaire laissé à la clôture du signalement  | Non | Echapper le texte
| Géolocalisation | Les coordonnées GPS du logement | Non
| Zone | Les zones dans lesquelles se trouve le signalement | Non

### Email export
Le user actif reçoit un email contenant son fichier en PJ.

Objet : `Signal-Logement {{territoire}} - Votre export de la liste des signalements`

Corps : 
`Bonjour,`

`Un export de la liste des signalements est disponible.`

`A bientôt sur Histologe !`