# Ecran d'introduction
Texte statique de présentation

# Adresse du logement
Dans le premier champ, on commence à saisir l'adresse dans le champ `Adresse du logement`.

Si on la trouve dans la liste, on peut cliquer dessus, et les champs `Numéro et voie` / `Code postal` / `Commune` sont remplis.

Mais on peut aussi cliquer sur le lien `Saisir une adresse manuellement`.

## Sélection sur carte
Un bouton apparait alors pour sélectionner le bâtiment sur une carte.
Une zone s'affiche sous le bouton avec une carte et des boutons pour annuler ou valider.

Quand on sélectionne un bâtiment sur la carte :
- on enregistre l'identifiant du bâtiment

# TODO : compléter...

# Transformation du brouillon en signalement

Si un bâtiment a été sélectionné sur la carte, on se sert de l'identifiant du bâtiment pour enregistrer la géolocalisation précise

## Qualifications

On regarde les pré-qualifications liées aux désordres sélectionnés (Non décence, RSD, Saleté) et on les lie attribue au signalement.

Selon le score, on peut ajouter ou non la pré-qualification d'insalubrité.

Si le score est inférieur à 10, qu'un désordre correspond et que l'assurance n'a pas été contactée : on peut avoir la pré-qualification Assurantiel.

Si le score est supérieur à 51 et qu'un désordre correspond : on peut avoir la pré-qualification Mise en sécurité.