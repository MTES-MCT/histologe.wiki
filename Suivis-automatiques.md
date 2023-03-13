# Suivis automatiques 

Certains suivis sont créés automatiquement suites à des actions dans le BO. Ils sont détaillés ici.

## Suivis visite

| Déclencheur | Auteur | Contenu | Partagé à l'usager | Notif BO | Email partenaire
| :--- | :--- | :--- | :---: | :---: | :---:
| Une date de visite future a été renseignée | Nom de l'agent + nom du partenaire | **Visite programmée** : une visite du logement situé {{adresse}} est prévue le **{{date}}**. <br/> La visite sera effectuée par {{nom partenaire opérateur}}. | Oui | Oui (sauf partenaire responsable visite) |  Oui (sauf partenaire responsable visite)
| Modification visite | Nom de l'agent + nom du partenaire | **Changement de date de visite :** la visite du logement initialement prévue le {{ancienne date}} a été décalée au **{{nouvelle date}}**. <br/> La visite sera effectuée par {{nom partenaire opérateur}}. | Oui | Oui (sauf partenaire responsable visite) | Oui (sauf partenaire responsable visite) 
| Rappel visite prévue à J-2 | Suivi automatique | **Rappel de visite** : la visite du logement situé {{adresse}} aura lieu le **{{date}}**. <br/> La visite sera effectuée par {{nom partenaire opérateur}}. | Oui | Oui (partenaire concerné uniquement) | Non | Non
| Conclusion visite renseignée | Nom de l'agent + du partenaire | Après visite du logement par {{nom partenaire opérateur}}, la situation observée du logement est : **{{conclusion visite}}**. <br/> **Commentaire** opérateur : {{commentaire}}. | Oui | Oui (sauf partenaire responsable visite) | Oui (sauf partenaire responsable visite)
| Annulation de la visite | Nom de l'agent + du partenaire | **Annulation de visite** : la visite du logement prévue le {{date}} a été annulée pour le motif suivant : {{commentaire}}. | Oui | Oui (sauf partenaire responsable visite) | Oui (sauf partenaire responsable visite)