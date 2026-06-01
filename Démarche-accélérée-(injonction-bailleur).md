## Contexte

Afin d'accélérer les résolutions de désordres, et éviter les procédures standard, nous lançons une expérience qui consiste à mettre le bailleur et le locataire en résolution amiable, en aidant le locataire avec un courrier et un e-mail officiels à destination du bailleur.

L'expérience est lancée uniquement sur certains territoires.

## Fonctionnement

### Formulaire

Au cours du formulaire, on propose aux locataires de passer par la démarche accélérée pour résoudre ses soucis.

#### Eligibilité

- Le territoire a accepté de lancer l'expérimentation
- Le déclarant est le locataire
- Le logement est sur le parc privé
- Le bailleur a déjà été prévenu
- Il n'y a aucun désordre dangereux pour la santé ou la sécurité de l'occupant

#### Changement de parcours

Après la saisie des informations du bailleur, on propose à l'usager de passer par la démarche accélérée.
Si il accepte, il doit saisir au moins une adresse e-mail ou une adresse postale.

A la fin du formulaire, après validation, on lui confirme qu'il est éligible ou non.

#### Conséquences si le signalement est éligible

Le signalement a un nouveau statut : INJONCTION_BAILLEUR.

Une référence temporaire est créée, elle ne sert que pour la durée de l'injonction.

Les agents ne sont pas prévenus. Mais les RT ont accès au signalement avec une page spécifique.

Si on dispose de l'e-mail du bailleur : un mail est envoyé au bailleur avec les informations concernant le signalement + un courrier officiel en pièce jointe.

Si on dispose de l'adresse postale du bailleur : le courrier officiel lui est envoyé par voie postale.

Le locataire reçoit l'accès à sa fiche suivi, sans lien de suivi direct.

### Espace bailleur

#### Connexion

Le bailleur doit saisir la référence du dossier ainsi qu'un code de 16 caractères alpha-numériques (groupes de 4, séparés par des tirets).

Les informations saisies ne sont pas sensibles à la casse.

#### Informations affichées au bailleur

- Civilité, prénom, nom de l'occupant
- Désordres déclarés
- Documents liés au dossier
- Coordonnées du bailleur
- Informations en fonction de sa réponse (voir ci-dessous)

#### Actions possibles

- Quelle réponse apportez-vous au locataire ?
  - Oui, je m'engage à réaliser les travaux nécessaires
  - Oui, je m'engage à réaliser les travaux nécessaires et j'ai déjà commencé les démarches
  - Oui, je m'engage à réaliser les travaux nécessaires et j'ai besoin d'un accompagnement
  - Non, je conteste les désordres déclarés et ne m'engage pas à réaliser de travaux

Si pas de nouvelles au bout de 3 semaines : on passe en statut NEED_VALIDATION (procédure classique)

Si réponse Non : on passe en statut NEED_VALIDATION

Si Oui / Oui, les démarches sont commencées : le signalement reste dans ce statut. On demande des nouvelles à l'usager de manière régulière.

Si Oui avec aide : le signalement reste dans ce statut. Des partenaires aux compétences spécifiques (AIDE_BAILLEURS) sont affectés automatiquement au dossier.

Si Oui / Oui, les démarches sont commencées / Oui avec aide : un contrat d'engagement est rédigé au nom du bailleur pour lui rappeler son engagement.

#### Arrêt de la procédure par le bailleur

Un bailleur a réalisé les travaux
Il souhaite l'indiquer pour cloturer la demarche

Ajouter sur la page de suivi, un bouton "Demander l'arrêt de la procédure"
Sur la page d'arrêt : 
Vous souhaitez arrêter la procédure. Veuillez indiquer la raison.
* Les travaux ont été faits. 
Une confirmation sera demandée à votre locataire. Tant que le locataire ne confirme pas ou n'infirme pas le dossier reste en injonction en cours.
* Autre
Votre dossier sera transmis aux services compétents pour instruction.

Dans tous les cas, on affiche un champ commentaire obligatoire `Préciser la situation`
Si le bailleur clique sur Autre : on met fin à la procédure et le dossier entre dans le parcours classique PDLHI.

Si le bailleur indique Travaux réalisés, côté usager ; 
- On lui envoie un mail de suivi
- Sur sa page de suivi, on affiche un suivi `Votre bailleur souhaite terminer la démarche pour le motif suivant : les travaux ont été réalisés. Veuillez confirmer ou non.`
2 boutons sur la page de suivi Usager, sous le suivi : 
- Oui, les travaux on bien été faits. Je souhaite arrêter à la démarche.
- Non, les travaux n'ont pas été faits. Je souhaite continuer la démarche

-> Quand il sélectionne "Non", on affiche un champ commentaire non obligatoire "Préciser la situation" + un message d'info `Votre dossier va être transmis aux services compétents.`
-> Quand il sélectionne "Oui", on affiche un message d'info `Votre dossier va être fermé.`

#### Messagerie

Une fois que le bailleur à données une réponse (quelle qu'elle soit) il à accès a un espace messagerie.
Cet espace reprend sa réponse et les échanges avec les services, il lui offre la possibilité d'envoyer des messages, qui généreront un suivi sur le dossier. Des documents peuvent être joints aux messages.


### Rappels

Si le bailleur accepte de faire les travaux, un mois après, on envoie une notification :
- au bailleur par le biais d'un template Brevo
- au locataire par le biais d'un suivi public

Ensuite, on renvoie un mail tous les mois, à la date du dernier suivi public.

`Tech : on utilise un cron qui appelle la commande remind-injonction-signalement`


### Espace de suivi usager

#### Fermeture de démarche accélérée par l'usager

Lorsque le dossier est en démarche accélérée, l'usager dans son espace de suivi, peut décider de
- demander l'arrêt de la procédure (et le signalement passe au statut INJONCTION_CLOSED, et un mail est envoyé au bailleur pour le prévenir)
- basculer en procédure administrative (et le signalement passe au statut NEED_VALIDATION ou ACTIVE si auto-affectation)

### BO

#### Dashboard
Un widget affiche le nombre de dossiers qui sont au statut INJONCTION_BAILLEUR, peu importe l'avancée.

#### Listing
Une nouvelle page permet d'accéder à l'ensemble des dossiers en cours de démarche accélérée, ou au statut démarche accélérée close. Accès limité aux RT et aux partenaires ayant la compétence AIDE_BAILLEURS.
Cette liste peut-être filtrée : 
- par territoire (pour les SA), 
- par la réponse apportée par le bailleur (pas de réponse, oui, oui avec aide, oui les travaux ont commencé) Les dossiers pour lesquels les bailleurs ont répondu non sont dans la liste de signalements "normale" car le dossier a basculé en pnlhi
- par le status du signalement, INJONCTION_BAILLEUR ou INJONCTION_CLOSED (statut quand l'usager met fin à la démarche)

Pour chaque signalement, on peut accéder à la fiche signalement, voir le courrier initial envoyé au bailleur, et si la démarche a été fermée par l'usager, on peut voir le courrier envoyé au bailleur lors de la cloture

#### Fiche signalement
Seuls les partenaires ayant la compétence AIDE_BAILLEURS peuvent être affectés.

Ces partenaires et les RT peuvent :
- changer les affectations
- ajouter un suivi
- ajouter, supprimer des fichiers

Les utilisateurs ayant accès au dossier peuvent créer un suivi a destination du bailleur qui sera notifié par email (si celui-ci est renseigné). 


