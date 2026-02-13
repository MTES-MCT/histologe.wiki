# Suivis 

Certains suivis sont créés manuellement, d'autres automatiquement suites à des actions dans le BO. 
Ils sont détaillés ici.


## Suivis générés par l'usager (manuels ou auto)
[Hors Injonction Bailleur, voir plus bas](https://github.com/MTES-MCT/histologe/wiki/Suivis#suivis-injonction-bailleur)

| Déclencheur | Auteur | Contenu | Partagé à l'usager | Catégorie |
| :--- | :--- | :--- | :---: | :---: | 
| l'usager ajoute un suivi | usager | {{ libre }} | Oui | MESSAGE_USAGER |
| l'usager ajoute un suivi dans les 30 jours après la fermeture du signalement | usager | {{ libre }} | Oui | MESSAGE_USAGER |
| l'usager demande la fermeture du dossier sur sa fiche suivi ou depuis la demande de feedback | usager | {{ usager }} souhaite fermer son dossier sur Signal Logement pour le motif suivant : {{ motif }} {{ commentaire }} | Oui | DEMANDE_ABANDON_PROCEDURE |
| l'usager demande la poursuite de la procédure depuis la demande de feedback | usager | {{ usager }} a indiqué vouloir poursuivre la procédure sur Signal Logement {{ commentaire }} | Oui | DEMANDE_POURSUITE_PROCEDURE |
| l'usager met à jour son signalement sur sa fiche suivi | l'usager | {{ usager }} a mis à jour {{ partie modifiée}} {{ liste des modifications }} | Oui | SIGNALEMENT_EDITED_FO |
| Un ou plusieurs documents ou photos usagers ont été supprimés par l'usager | Usager | Photo/Document supprimé par l'usager :{{liste des documents}}* | Non | DOCUMENT_DELETED_BY_USAGER
| xxx | xxx | xxx | xxx | xxx |


## Suivis liés au statut du signalement et des affectations 

| Déclencheur | Auteur | Contenu | Partagé à l'usager | Catégorie |
| :--- | :--- | :--- | :---: | :---: | 
| Un RT refuse un signalement | RT | Signalement cloturé car non-valide avec le motif suivant : {{ motif }} | Oui | SIGNALEMENT_IS_REFUSED |
| Un RT accepte un signalement, ou auto-affectation | RT / Utilisateur système | Signalement validé | Oui | SIGNALEMENT_IS_ACTIVE |
| Un RT Cloture un signalement | RT | Le signalement a été clôturé pour tous les partenaires avec le motif suivant {{motif clôture}} | Oui | SIGNALEMENT_IS_CLOSED |
| Un RT rouvre un signalement | RT | Signalement rouvert pour tous les partenaires | Oui/Non | SIGNALEMENT_IS_REOPENED |
| Crée automatiquement quand il y a une première acceptation d'affectation | Utilisateur système | Suite à votre signalement, le ou les partenaires compétents sur votre dossier ont été informés et ont validé la prise en charge de votre dossier. | Oui | AFFECTATION_IS_ACCEPTED |
| Un partenaire refuse une affectation | Partenaire | Le signalement a été refusé avec le motif suivant {{motif refus}} | Non | AFFECTATION_IS_REFUSED |
| Un partenaire rouvre son affectation | Partenaire | Signalement rouvert pour {{partenaire}} | Non/Oui | SIGNALEMENT_IS_REOPENED |
| Un partenaire ferme son affectation | Partenaire | Le signalement a été clôturé pour {{partenaire}} avec le motif suivant {{motif clôture}} | Non | AFFECTATION_IS_CLOSED |
| xxx | xxx | xxx | xxx | xxx |


## Suivis automatiques techniques 

| Déclencheur | Auteur | Contenu | Partagé à l'usager | Catégorie |
| :--- | :--- | :--- | :---: | :---: | 
| Envoyé automatiquement à intervalle régulier | NULL | Un message automatique a été envoyé à l'usager pour lui demander de mettre à jour sa situation. | Non | ASK_FEEDBACK_SENT |
| 30 minutes après l'enregistrement du dossier s'il manque des fichiers | Utilisateur système | Bonjour, Vous avez signalé un problème sur un logement. Votre dossier a bien été enregistré par nos services. Afin de nous aider à traiter au mieux votre dossier, veuillez nous fournir : {{liste des documents}} | Oui | ASK_DOCUMENT |
| xxx | xxx | xxx | xxx | xxx |

## Suivis générés depuis la fiche signalement BO 

| Déclencheur | Auteur | Contenu | Partagé à l'usager | Catégorie |
| :--- | :--- | :--- | :---: | :---: | 
| le partenaire ajoute un suivi | partenaire | {{ libre }} | Oui / Non | MESSAGE_PARTNER |
| Edition de l'adresse | Nom de l'agent + nom du partenaire | L'adresse du logement a été modifiée par {{nom partenaire}} | Non | SIGNALEMENT_EDITED_BO
| Edition des coordonnées occupant | Nom de l'agent + nom du partenaire | Les coordonnées du foyer ont été modifiées par {{nom partenaire}} | Non | SIGNALEMENT_EDITED_BO
| Edition des coordonnées tiers déclarant | Nom de l'agent + nom du partenaire | Les coordonnées du tiers déclarant ont été modifiées par {{nom partenaire}} | Non | SIGNALEMENT_EDITED_BO
| Edition des coordonnées bailleur | Nom de l'agent + nom du partenaire | Les coordonnées du bailleur ont été modifiées par {{nom partenaire}} | Non | SIGNALEMENT_EDITED_BO
| Edition des info logement | Nom de l'agent + nom du partenaire | Les informations sur le logement ont été modifiées par {{nom partenaire}} | Non | SIGNALEMENT_EDITED_BO
| Edition de la situation du foyer | Nom de l'agent + nom du partenaire | La situation du foyer a été modifiée par {{nom partenaire}} | Non | SIGNALEMENT_EDITED_BO
| Edition de la procédure et démarches | Nom de l'agent + nom du partenaire | Les procédures et démarches ont été modifiées par {{nom partenaire}} | Non | SIGNALEMENT_EDITED_BO
| Un ou des documents partenaires ont été ajoutés au signalement | Nom de l'agent + nom du partenaire | {{ nb }} documents liés à la procédure ont été ajoutés au signalement : {{liste des documents}}* | Oui/Non | NEW_DOCUMENT
| Un ou des documents situation usager ont été ajoutés au signalement | Nom de l'agent + nom du partenaire | {{ nb }} documents sur la situation usager ont été ajoutés au signalement : <br/>{{liste des documents}}* | Oui/Non | NEW_DOCUMENT
| Une ou des photos ont été ajoutés au signalement | Nom de l'agent + nom du partenaire | Une ou plusieurs photos ont été ajoutées au signalement, concernant les désordres suivants : <br/>{{liste des désordres associés}}** | Oui/Non | NEW_DOCUMENT
| Un ou plusieurs documents partenaires ont été supprimés | Nom de l'agent + nom du partenaire | {{nom partenaire}} a supprimé les documents suivants : <br/>{{liste des documents}}* | Non | DOCUMENT_DELETED_BY_PARTNER
| xxx | xxx | xxx | xxx | xxx |

*Les documents sont affichés sous forme de liste non ordonnée. On affiche : le nom du document suivi de son type entre parenthèses.    
Exemple : `nomdufichier52648.pdf (Arrêté municipal)` 

**Les désordres sont affichés sous forme de liste non ordonnée.

## Suivis visite

| Déclencheur | Auteur | Contenu | Partagé à l'usager | Catégorie |
| :--- | :--- | :--- | :---: | :---: | 
| Rappel visite à prévoir, 15 jours après acceptation de l'affectation | NULL | La réalisation d'une visite est nécessaire pour caractériser les désordres signalés. Merci de renseigner la date ou ... | Non | INTERVENTION_IS_REQUIRED
| Rappel visite prévue à J-2 | NULL | **Rappel de visite** : la visite du logement situé {{adresse}} aura lieu le **{{date}}**. <br/> La visite sera effectuée par {{nom partenaire opérateur}}. | Oui  | INTERVENTION_PLANNED_REMINDER
| Aucune date de visite renseignée 15 jours après que le partenaire avec la compétence "visite" a accepté l'affectation | NULL | Aucune information de visite n'a été renseignée pour le logement. Merci de programmer une visite dès que possible ! | Non | INTERVENTION_IS_REQUIRED
| Une date de visite future a été renseignée | Nom de l'agent + nom du partenaire | **Visite programmée** : une visite du logement situé {{adresse}} est prévue le **{{date}}**. <br/> La visite sera effectuée par {{nom partenaire opérateur}}. | Oui | INTERVENTION_IS_CREATED
| Modification visite | Nom de l'agent + nom du partenaire | **Changement de date de visite :** la visite du logement initialement prévue le {{ancienne date}} a été décalée au **{{nouvelle date}}**. <br/> La visite sera effectuée par {{nom partenaire opérateur}}. | Oui  | INTERVENTION_IS_RESCHEDULED
| Conclusion visite renseignée | Nom de l'agent + du partenaire | Après visite du logement par {{nom partenaire opérateur}}, la situation observée du logement est : **{{conclusion visite}}**. <br/> **Commentaire** opérateur : {{commentaire}}. | Oui   | INTERVENTION_IS_CREATED
| Conclusion visite non effectuée | Nom de l'agent + du partenaire | La visite du logement prévue le {{date}} n'a pas pu avoir lieu pour le motif suivant : {{commentaire}}. | Oui/Non | INTERVENTION_HAS_CONCLUSION
| Annulation de la visite | Nom de l'agent + du partenaire | **Annulation de visite** : la visite du logement prévue le {{date}} a été annulée pour le motif suivant : {{commentaire}}. | Oui  | INTERVENTION_IS_CANCELED
| Edition de la conclusion de visite |  Nom de l'agent + du partenaire | Edition de la conclusion de visite par {{nom partenaire opérateur}}  | Oui / Non | INTERVENTION_HAS_CONCLUSION_EDITED 
| Edition de la conclusion de visite |  Nom de l'agent + du partenaire | Les informations sur la visite du logement effectuée le {{ date}} par {{nom partenaire opérateur}} ont été modifiées  | Oui / Non | INTERVENTION_HAS_CONCLUSION_EDITED 
| Photos de visite |  Nom de l'agent + du partenaire | {{nom partenaire opérateur}} a ajouté {{ nb }} photos de la visite du {{date}} :<br/> {{liste des photos}}* | Oui | NEW_DOCUMENT   
| Visite n'a pas pu avoir lieu | Nom de l'agent + du partenaire | La visite du logement prévue le {{ date }} n'a pas pu avoir lieu pour le motif suivant : {{motif}} | Oui | INTERVENTION_IS_ABORTED |
| xxx | xxx | xxx | xxx | xxx |

*Les photos sont affichées sous forme de liste non ordonnée. On affiche : le nom du document suivi de sa description. Si aucun description on affiche `Pas de description`    
Exemple : `nomdufichier52648.jpg : description du fichier` 


## Suivis créés depuis SISH / SCHS /Idoss
| Auteur | Contenu | Partagé à l'usager | Catégorie |
| :--- | :--- | :---: | :---: | 
| utilisateur systeme | Visite de contrôle programmée : une visite de contrôle du logement situé {{ adresse }} est prévue le {{ date }}.<br />La visite de contrôle sera effectuée par {{ partenaire }}. | Oui/Non | INTERVENTION_CONTROLE_IS_CREATED |
| utilisateur systeme | La date de visite de contrôle dans SI-Santé Habitat (SI-SH) a été modifiée ; La nouvelle date est le {{ date }}. | Oui/Non | INTERVENTION_CONTROLE_IS_RESCHEDULED |
| utilisateur systeme | Visite de contrôle réalisée : une visite de contrôle du logement situé {{ adresse }} a été effectuée le {{ date }}.<br />La visite de contrôle a été réalisée par {{ partenaire }}. | Oui/Non | INTERVENTION_CONTROLE_IS_DONE |
| utilisateur systeme | L'arrêté {{ numéro_arrete }} du {{ date_arrete }} dans le dossier de {{ numéro dossier sish }}.<br />Type arrêté: {{ libre }}  /  Un arrêté de mainlevée {{ numéro_arrete_ml }} du {{ dateML }} a été pris pour l'arrêté {{ numéro_arrete }} du {{ date_arrete }} dans le dossier de {{ numéro dossier sish }}. | Oui/Non | INTERVENTION_ARRETE_IS_CREATED |
| utilisateur systeme | Un arrêté de mainlevée {{ numéro_arrete_ml }} du {{ dateML }} a été pris pour l'arrêté  {{ numéro_arrete }} du {{ date_arrete }} dans le dossier de {{ numéro dossier sish }}. | Oui/Non | INTERVENTION_ARRETE_IS_RESCHEDULED |
| utilisateur systeme | Visite réalisée : une visite du logement situé {{ adresse }} a été effectuée le {{ date }}.<br />La visite a été réalisée par {{ partenaire }}. | Oui/Non | INTERVENTION_IS_DONE |
| Utilisateur système | Le signalement a été accepté / remis en attente / refusé / cloturé par {{ interconnexion / partenaire }} | Non | SIGNALEMENT_STATUS_IS_SYNCHRO |
| utilisateur système | Message provenant d\'esabora SCHS : {{ libre}} | Non | MESSAGE_ESABORA_SCHS |
| xxx | xxx | xxx | xxx |


## Suivis injonction bailleur

| Déclencheur | Auteur | Contenu | Partagé à l'usager | Catégorie |
| :--- | :--- | :--- | :---: | :---: | 
| le bailleur répond sur son espace | NULL | Le bailleur s'engage à résoudre les désordres signalés. | Oui | INJONCTION_BAILLEUR_REPONSE_OUI |
| le bailleur répond sur son espace | NULL | Le bailleur s'engage à résoudre les désordres signalés. | Oui | INJONCTION_BAILLEUR_REPONSE_OUI_AVEC_AIDE |
| le bailleur répond sur son espace | NULL | Le bailleur s'engage à résoudre les désordres signalés, et indique que les démarches ont déjà commencé | Oui | INJONCTION_BAILLEUR_REPONSE_OUI_DEMARCHES_COMMENCEES |
| le bailleur répond sur son espace | NULL | Le bailleur refuse de résoudre les désordres signalés, le signalement va être pris en charge par les partenaires compétents. | Oui | INJONCTION_BAILLEUR_REPONSE_NON |
| le bailleur répond sur son espace | NULL | Libre | Non | INJONCTION_BAILLEUR_REPONSE_COMMENTAIRE |
| le bailleur répond sur son espace | NULL | Le bailleur souhaite arrêter la procédure d'injonction, le signalement va être pris en charge par les partenaires compétents. | Oui | INJONCTION_BAILLEUR_BASCULE_PROCEDURE_PAR_BAILLEUR |
| le bailleur répond sur son espace | NULL | Libre | Non | INJONCTION_BAILLEUR_BASCULE_PROCEDURE_PAR_BAILLEUR_COMMENTAIRE |
| créé automatique 3 semaines après début | utilisateur système | La procédure d'injonction a expiré pour le bailleur. Le signalement est désormais en attente de validation. | Oui | INJONCTION_BAILLEUR_EXPIREE |
| l'usager demande l'arrêt de la procédure | Usager | {{ usager }}  a clôturé son dossier en démarche accélérée pour le motif suivant :{{ motif }} Détails du motif d\'arrêt de procédure : {{ commentaire }} | Oui | INJONCTION_BAILLEUR_CLOTURE_PAR_USAGER |
| l'usager demande l'arrêt de la démarche accélérée | Usager | {{ nom usager }} a indiqué vouloir basculer de la démarche accélérée vers la procédure administrative Commentaire : {{libre}} | Oui | INJONCTION_BAILLEUR_BASCULE_PROCEDURE_PAR_USAGER |
| xxx | xxx | xxx | xxx | xxx |



