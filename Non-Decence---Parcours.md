# Non décence énergétique - Parcours d'usage (phase 1 expé)

La phase 1 consiste à adapter le formulaire Histologe existant pour identifier les potentiels cas de non décence énergétique et les inclure dans un parcours spécifique.     
Le parcours d'usage consiste à vérifier certaines informations saisies dans le formulaire actuel et d'ajouter une étape en fonction des données renseignées par l'usager.      
La [modélisation du parcours](https://miro.com/app/board/uXjVPCmxBhw=/?share_link_id=981465471317) est visible sur Miro 🔗.

L'expérimentation a lieu sur deux territoires : 
- Puy de dôme (63) 
- Yonne (89)

## Etape 1 - Identité
Sur la page d'accueil, l'usager saisit le code postal de son logement.
OU, sur la page /signalement, l'usager saisit l'adresse et le code postal de son logement    
- Le logement est localisé sur l'un des territoires d'expérimentation (63 ou 89), on continue le parcours non décence énergétique
- Le logement est localisé dans un autre territoire -> parcours classique Histologe

## Etape 2 - Problèmes
Si le locataire saisit au moins l'un des désordres suivant (catégorie "confort du logement") : 
1. Le chauffage ne fonctionne pas bien
    - Très mauvais état : *il fait très chaud dans mon logement l’été (ex : baies vitrées avec forte exposition au soleil, absence de stores…) ou le système de chauffage ne fonctionne pas en hiver.*
    - Mauvais état : *le chauffage est insuffisant j'utilise des appareils d’appoint pour me tenir chaud.*
2. De l'air s'infiltre dans mon logement
    - Très mauvais état : *Infiltration ou fuite d'air dans plus de deux des éléments suivants : toit, charpente, façades, murs extérieurs. Sensation de courant d'air régulière ou très fréquente.*
    - Mauvais état : *Infiltration ou fuite d'air dans deux des éléments suivants : toit, charpente, façades, murs extérieurs. Sensation de courant d'air régulièrement ou ponctuellement.*
3. Mes factures de chauffage sont anormalement élevées
    - Très mauvais état : *Ma facture est trop élevée et le chauffage est limité dans le logement.* 
4. Mon logement est mal isolé
    - Très mauvais état : *Le DPE indique une étiquette énergie F ou G ou n’a pas été fait. J’ai tout le temps la sensation d'avoir froid en hiver et/ou très chaud en été.*
    - Mauvais état : *Le DPE indique une étiquette énergie D ou E. J’ai souvent la sensation d'avoir froid en hiver et/ou très chaud en été.*
5. J'utilise un appareil d'appoint pour le chauffage
    - Très mauvais état : *J’utilise plusieurs chauffages d'appoint et/ou des pièces principales ne possèdent pas de moyen de chauffage.*
    - Mauvais état : *J'utilise régulièrement un chauffage d'appoint ?*
➡️ On continue vers le parcours non décence énergétique

S'il sélectionne d'autres désordres mais aucun de ceux ci-dessus ➡️ Parcours Histologe classique

## Etape 3 - Détails
L'usager saisit les détails de ses désordres comme sur le parcours classique.

## Etape 3.b - Non décence énergétique
Il s'agit ici de créer une étape supplémentaire pour les usagers remplissant les conditions énoncées aux étapes précédentes.
1. Question date bail (établissement ou renouvellement)
    - Si avant 01/01/2023 -> On passe à l'étape 4 - Logement (retour parcours classique Histologe)
    - Si à partir 01/01/2023 -> question suivante
2. Question diagnostic DPE disponible ?
    - Si Oui -> Question suivante
    - Si non -> On passe à l'étape 4 - Logement et le signalement sera taggé "DPE à vérifier"
3. Question date DPE ?
    - Si à partir du 01/01/2023 -> 1 seul champ à renseigner
    - Avant 01/01/2023 -> 2 champs à renseigner + [calcul](https://github.com/MTES-MCT/histologe/wiki/Non-Decence---Calcul) à faire
4. Comparaison [seuil de non décence](https://github.com/MTES-MCT/histologe/wiki/Non-Decence---Calcul)
    - Si > à 450kWh/m²/an -> Tag "non décence énergétique"
    - Si < ou = à 450kWh/m²/an -> Tag "décence énergétique OK"

Une fois ces infos renseignées, on passe à l'étape suivante.

## Etape 4 - Logement
Questions habituelles du formulaire Histologe.     
On reporte la surface du logement si renseignée en étape 3.B.

## Etape 5 - Validation
On ajoute un récapitulatif concernant la non décence énergétique.    
L'usager dépose le signalement. Lors du dépôt, plusieurs informations sont vérifiées : 
- Les infos précédemment citées pour tagguer le signalement correctement
- Si la commune du logement fait partie d'une zone permis de louer (voir ci-dessous)
- Si l'occupant est allocataire

### Tags du signalement
- **Non décence énergétique** : la date du bail est à partir du 01/01/2023 et la conso énergétique est **supérieure** à 450kWh/m²/an
- **Energie OK** : la date du bail est à partir du 01/01/2023 et la conso énergétique est **inférieure ou égale** à 450kWh/m²/an
- **Energie à vérifier** : la date du bail est à partir du 01/01/2023 mais l'usager n'avait pas son DPE

### Zones permis à louer
Pour les communes concernées par le permis de louer : 
- Un email spécifique est envoyé à l'usager
- Un document supplémentaire est à envoyer à l'usager

**Puy de dôme (63)** 
| Commune | Code INSEE | Code postal
| :--- | :--: | :--:
| Thiers | 63430 | 63300
| Châteldon | 63102 | 63290
| Courpière | 63125 | 63120

**Yonne (89)**
| Commune | Code INSEE | Code postal
| :--- | :--: | :--:
| Joigny | 89206 | 89300
| Saint-Julien-du-Sault | 89348 | 89330
| Seignelay | 89382 | 89250
| Tonnerre | 89418 | 89700

### Allocataire
Les occupants allocataires sont également pris en charge par l'opérateur (CAF ou MSA) pour suspension de l'aide au logement -> l'affectation est différente