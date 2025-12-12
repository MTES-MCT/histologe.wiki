# Relances automatiques

Tous les jours à 6h du matin, un cron execute la commande `php bin/console app:ask-feedback-usager`

Cette commande envoie des mails de relance aux usagers pour leur demander s'il y a du nouveau de leur côté (et en même temps créé un suivi de type `ASK_FEEDBACK_SENT`), de la façon suivante : 
Pour toutes les relances, sont concernés les signalements au **statut en_cours**, **non importés**, **sans demande d'abandon de procédure**

**1ère relance :** les signalements n'ayant pas eu de suivi public **depuis 45 jours**, et 0 suivi de type `ASK_FEEDBACK_SENT` depuis

**2ème relance :** les signalements n'ayant pas eu de suivi public **depuis 75 jours**, et **un seul suivi** de type `ASK_FEEDBACK_SENT` il y a **plus de 30 jours**

**3ème relance :** les signalements ayant eu **2 et seulement 2 suivis** de type `ASK_FEEDBACK_SENT` dont le dernier a **plus de 30 jours**

**Boucle de relance :** les signalements ayant **au moins 3 suivis** de type `ASK_FEEDBACK_SENT` dont le dernier a **plus de 90 jours**


Dès qu'il y a un nouveau suivi public, on recommencera à la 1ère relance au bout de 45 jours.
Pour la 3è relance, et la relance en boucle, le mail envoyé à l'usager contient les boutons "poursuivre la procédure" et "arrêter la procédure"