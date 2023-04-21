Des notifications sont disponibles sur le BO de la plateforme.
- Accès : menu > notifications
- Les notifications dépendent des rôles
- Les notifications dépendent de l'état des signalements
- Les notifications sont déclenchées par différentes actions

## Notifications de visite

| Déclencheur | Contenu | Agents | Resp. territoire | Super Admin
| :--- | :--- | :---: | :---: | :---:
| Une date de visite future a été renseignée | ID signalement / Date / Une visite du logement a été programmée / Auteur | O <br/> (sauf partenaire concerné) | O <br/> (sauf si auteur) | N
| Aucune date de visite renseignée 15 jours après que le partenaire avec la compétence "visite" a accepté l'affectation | ID signalement / Date / Veuillez renseigner une date de visite / Message automatique | O <br/> (si compétence visite) | O | N
| Modification de la date de visite | ID signalement / Date / La date de visite du logement a été modifiée / Auteur | O <br/> (sauf partenaire concerné) | O <br/> (sauf si auteur) | N
| Rappel visite à J-2 | ID signalement / Date / La date de visite du logement a été modifiée / Message automatique | O <br/> (partenaire concerné uniquement) | N | N
| Rappel à J+2 pour renseigner la conclusion (si non renseignée) | ID signalement / Date / Veuillez renseigner la conclusion de la visite du logement / Message automatique | O <br/> (partenaire concerné uniquement) | N | N
| Conclusion de visite renseignée | ID signalement / Date / La conclusion de visite du logement est disponible / Auteur | O <br/> (sauf partenaire concerné) | O <br/> (sauf si auteur) | N
| Conclusion => visite non effectuée | ID signalement / Date / La visite du logement n'a pas pu avoir lieu / Auteur | O <br/> (sauf partenaire concerné) | O <br/> (sauf si auteur) | N
| Annulation de la visite | ID signalement / Date / La visite du logement a été annulée / Auteur | O <br/> (sauf partenaire concerné) | O <br/> (sauf si auteur) | N

