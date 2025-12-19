# Messages classiques (messages flash)
Les messages de succès ou d'échec à afficher suite a une action qui recharge la page fonctionne selon le système traditionnels des messages flash du framework Symfony : 
Deux possibilités : 
- envoie d'un message simple : 
```php
$this->addFlash('error', 'Veuillez sélectionner un format pour l\'export.');
```
- envoie d'un message composé d'un titre et du message : 
```php
$this->addFlash('success', ['title' => 'Étiquette ajoutée', 'message' => 'L\'étiquette a bien été ajoutée.']);
```
Le template d'affichage de ces message est le fichier `flash-messages.html.twig`

# Messages sans rechargement de page
Pour les retours d'actions sans rechargement de page il existe un système javascript permettant d'afficher les message de succès ou d'échec.
Pour cela le controller appelé doit retourner un tableau JSON indiquant le comportement à effectuer.
Tous les éléments du tableau JSON sont facultatifs, ci-dessous une documentation par l'exemple, du cas le plus simple au plus complexe.

Les fichiers gérant le comportement js sont `component_json_response_handler.js` et `ajax_form_handler.js`

## Message en retour du clic sur un lien sans modification de la page : 
Exemple : Lien "Télécharger le PDF" du menu action de la fiche signalement. 

Premièrement on ajoute la classe css `simple-ajax-link` sur le lien 
```twig
<a href="{{ path('back_signalement_gen_pdf',{uuid:signalement.uuid}) }}"
    class="fr-nav__link fr-btn--icon-left fr-icon-file-download-line simple-ajax-link"
    title="Télécharger le PDF">
    Télécharger le PDF
</a>
```
Ensuite on modifie la réponse du controller pour retourner le tableau JSON du comportement. Ici on retourne l'indication `stayOnPage` => true pour indiquer de ne pas recharger la page et un tableau de message flash, chaque message flash doit contenir un `type`, un ``title et un `message`
```php
$flashMessages[] = ['type' => 'success', 'title' => 'Export envoyé', 'message' => $message];
return $this->json(['stayOnPage' => true, 'flashMessages' => $flashMessages]);
```