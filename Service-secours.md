## Formulaire service secours

>[!IMPORTANT]
>🖌️ Le prototype mobile est [visible ici](https://xd.adobe.com/view/863726a7-1019-4e04-aeba-0599f378c8ee-d364/).
>ℹ️ Le tableau détaillant les différents champs est [à consulter ici](https://docs.google.com/spreadsheets/d/19ZORZSACPDRojyRFFTSVaH7UemMC8YnX573wcoxzxH0/edit?gid=0#gid=0) 
Accès : drive Histologe > 4. Plateforme > 1- FO > Grille de signalement > Formulaire police (2026)

### Parcours
1. J'accède à l'URL
2. Je clique sur "Ajouter" dans le fenêtre qui me propose d'ajouter la PWA à mon écran d'accueil
3. J'accède à la PWA
4. J'accède à la première étape du signalement
5. Je remplis le signalement voir le [tableau](/) détaillant les champs de chaque étape
6. Je clique sur "Valider le signalement"
7. J'accède à l'écran de succès de dépôt du signalement sur le quel je peux : 
     - Télécharger le PDF du signalement
     - Retourner à l'accueil de la PWA

#### Conséquences : 
- Le signalement est enregistré sur le territoire, provenance "formulaire secours"
- Un e-mail avec le lien de suivi est envoyé à **l'occupant** SI une adresse mail est renseignée
- Pas d'email de suivi envoyé au déclarant

#### Autres règles
- On récupère automatiquement le nom du service ou de l'organisme
- On récupère automatiquement un nom et une adresse email pour le déclarant : il s'agit de l'email et du nom du central
- Si on n'a pas d'email pour l'occupant, on fait comme pour les imports càd mettre l'adresse mail inconnu@inconnu
- L’adresse est filtrée en fonction du territoire rattaché au service. L'utilisateur ne peut saisir / sélectionner qu'une adresse appartenant à ce territoire.

### Formulaire
Il est découpé en 5 parties : 
- [Vos coordonnées](https://xd.adobe.com/view/863726a7-1019-4e04-aeba-0599f378c8ee-d364/screen/920293d8-454e-4118-b1f6-86bec378205f/) : les coordonnées du déclarant
- [Infos sur le logement](https://xd.adobe.com/view/863726a7-1019-4e04-aeba-0599f378c8ee-d364/screen/9172149b-5b5a-4fa5-855d-96f45f72392e/) : adresse, nature du logement, etc.
- [Occupation du logement](https://xd.adobe.com/view/863726a7-1019-4e04-aeba-0599f378c8ee-d364/screen/eac423d2-5981-454d-9feb-a57d4856565a/) : coordonnées de l'occupant, nbr de personnes, enfants, etc.
- [Bailleur / propriétaire](https://xd.adobe.com/view/863726a7-1019-4e04-aeba-0599f378c8ee-d364/screen/9d4c05bd-5b9c-47e2-ac14-93045a6c5983/) : coordonnées du bailleur, coordonnées du syndic.
- [Désordres](https://xd.adobe.com/view/863726a7-1019-4e04-aeba-0599f378c8ee-d364/screen/fe5e5cb8-b939-48fb-b283-27987db4aed5/) : liste des désordres (cases à cocher)

Tous les champs sont détaillés [dans ce tableau](https://docs.google.com/spreadsheets/d/19ZORZSACPDRojyRFFTSVaH7UemMC8YnX573wcoxzxH0/edit?gid=0#gid=0)
Les textes sont récupérables sur [le prototype](https://xd.adobe.com/view/46e409da-347a-4388-89e0-231e061a3060-13b7/) en mode développement.

#### Page de récap [voir ici](https://xd.adobe.com/view/863726a7-1019-4e04-aeba-0599f378c8ee-d364/screen/b7608f75-f1de-4760-ba30-85d7782d85f5/)
- On affiche uniquement les info renseignées, pour éviter que ce soit trop long
- Quand on clique sur l'icône d'édition -> on est renvoyé vers l'étape correspondante ℹ️ Ca peut être ajouté dans un 2nd temps

### Notes UI 
- Dans le prototype, j'ai inclus le splash screen pour la pwa mais il faudra le décliner en plusieurs formats. On verra en temps voulu
- J'ai également fait passé la barre de tâches du haut de l'appareil (ou on a la batterie, l'icône réseau etc.) avec le fond bleu foncé, normalement on peut le forcer
- J'ai ajouté le stepper du DSFR ça me paraît pas mal pour monter que c'est rapide + en termes d'UX c'est vraiment top pour savoir où on en est
- Je sais plus ce qui est possible en termes de design et contenu sur la boîte de dialogue pour inviter à installer la PWA, il faudra qu'on voit ce qu'on fait 