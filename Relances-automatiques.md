# Relances automatiques

Tous les jours à 6h du matin, un cron execute la commande `php bin/console app:ask-feedback-usager`

Cette commande envoie des mails de relance aux usagers pour leur demander s'il y a du nouveau de leur côté (et en même temps créé un suivi de type `ASK_FEEDBACK_SENT`), de la façon suivante : 
Pour toutes les relances, sont concernés les signalements au **statut en_cours**, **non importés**, **sans demande d'abandon de procédure**

**1ère relance :** les signalements n'ayant pas eu de suivi public **depuis 45 jours**, et 0 suivi de type `ASK_FEEDBACK_SENT` depuis

**2ème relance :** les signalements n'ayant pas eu de suivi public **depuis 75 jours**, et **un seul suivi** de type `ASK_FEEDBACK_SENT` il y a **plus de 30 jours**

**3ème relance :** les signalements ayant eu **2 et seulement 2 suivis** de type `ASK_FEEDBACK_SENT` dont le dernier a **plus de 30 jours**

**Boucle de relance :** les signalements ayant **au moins 3 suivis** de type `ASK_FEEDBACK_SENT` dont le dernier a **plus de 90 jours**


Une fois qu'un usager a reçu 3 relances, on reste ensuite sur une relance tous les 90 jours (avec les boutons poursuivre et abandonner systématiquement) même s'il y a des réponses usager ou partenaire. On ne repart pas sur le cycle 45-30-30
C'est bien 90 jours après un suivi visible usager (de l'usager ou du partenaire) ou 90 jours après la relance précédente s'il n'y a pas eu de suivi visible usager