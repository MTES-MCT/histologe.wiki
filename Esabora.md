## Principe
[Esabora](https://esabora.com/qui-sommes-nous/) est l'éditeur du logiciel PourMesDossiers une solution de gestion de de dossiers. La solution PourMesDossiers SCHS est utilisée par les SCHS de certains territoires pour gérer des dossiers de signalement.

Pour éviter le double emploi des solutions, un interfaçage avec Histologe a été effectué par Esabora, basé sur des webservices (WS).
<br>Les interfaçages permettront de : 
* Créer un dossier dans un sas intermédiaire de PourMesDossiers à partir d'un signalement déposé sur Histologe
* Interroger le statut des dossiers du sas PourMesDossiers
* Mettre à jour le signalement sur Histologe en y ajoutant des suivis automatiques à partir des infos récupérées sur PourMesDossiers

### Partenaires concernés
Esabora est utilisé par 3 partenaires : 
* Le SCHS de Pau (64)
* Le SCHS de Grasse (06)
* Le SCHS de Lille (59) - en test

## Création d'un dossier dans le sas Esabora
1. Création du signalement sur Histologe
2. Affectation du signalement au SCHS utilisant Esabora
3. Création du dossier dans le sas Esabora
    1. Validé : dossier importé
    2. Non validé : dossier non importé 
4. Instruction du dossier dans Esabora

## Interrogation sur le statut d'un dossier dans le sas Esabora
1. Deux fois par jour : interrogation de l'API Esabora (transmission de la référence du signalement Histologe)
2. Récupération du statut du dossier dans le SAS. 
3. Mise à jour du statut de l'affectation en fonction de la valeur retournée : 
    1. Importé (I) ▶️ Statut affectation _acceptée_
    2. Non importé (N) ▶️ Statut affectation _refusée_
    3. A traiter (A) ▶️ Statut affectation _en cours_

## Mise à jour des dossiers
1. Deux fois par jour : interrogation de l'API Esabora (transmission de la référence du signalement Histologe)
2. Vérification des informations du dossier sur Esabora
3. Récupération des infos du dossier (Statut, Etat, informations complémentaires)
4. Si mise à jour, création d'un suivi dans le signalement sur Histologe

