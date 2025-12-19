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

## Message suite au clic sur un lien (sans impact sur les données affichées de la page) : 
Exemple : Action "Télécharger le PDF" du menu action de la fiche signalement. 

Premièrement on ajoute la classe css `simple-ajax-link` sur le lien 
```twig
<a href="{{ path('back_signalement_gen_pdf',{uuid:signalement.uuid}) }}"
    class="fr-nav__link fr-btn--icon-left fr-icon-file-download-line simple-ajax-link"
    title="Télécharger le PDF">
    Télécharger le PDF
</a>
```
Ensuite on modifie la réponse du controller pour retourner le tableau JSON. Ici on retourne l'indication `stayOnPage` => true pour indiquer de ne pas recharger la page et un tableau de message flash, chaque message flash doit contenir un `type`, un `title` et un `message`
```php
$flashMessages[] = ['type' => 'success', 'title' => 'Export envoyé', 'message' => $message];
return $this->json(['stayOnPage' => true, 'flashMessages' => $flashMessages]);
```

## Message suite à la soumission d'une modale (sans impact sur les données affichées de la page) : 
Exemple : Action "Envoyer le lien de suivi" du menu action de la fiche signalement. 

Premièrement on s'assure que la modale soit englobé dans un `<div data-ajax-form>` afin qu'elle soit soumise en ajax
```twig
<div data-ajax-form>
    {% include '_partials/_modal_send_lien_suivi.html.twig' %}
</div>
```
Ensuite on modifie la réponse du controller pour retourner le tableau JSON. Ici on retourne l'indication de ne pas recharger la page, le message de succès, et l'indication de refermer la modale. 
```php
$flashMessages[] = ['type' => 'success', 'title' => 'Lien de suivi envoyé', 'message' => 'Le lien de suivi a été envoyé par e-mail.'];
return $this->json(['stayOnPage' => true, 'flashMessages' => $flashMessages, 'closeModal' => true]);
```
En cas d'erreur on retournerait la même chose mais avec un message de `type` `alert` et sans fermeture de la modale.
```php
$flashMessages[] = ['type' => 'alert', 'title' => 'Erreur', 'message' => 'Le lien de suivi n\'a pas pu être envoyé par e-mail.'];
return $this->json(['stayOnPage' => true, 'flashMessages' => $flashMessages]);
```

## Message suite à la soumission d'une modale (avec impact sur les données affichées de la page) : 
Exemple : Soumission de la modale "Modifier les coordonnées du foyer" de la fiche signalement

Comme toujours la modale doit être englobé dans un `<div data-ajax-form>` afin qu'elle soit soumise en ajax
```twig
<div data-ajax-form>
    {% include 'back/signalement/view/edit-modals/edit-coordonnees-foyer.html.twig' %}
</div>
```

Ensuite on effectue un travail préparatoire pour séparer en template distincts les parties de la page contenant les données qui vont changer suite à notre action.
Ici il s'agit de `back/signalement/view/header/_title.html.twig` et `back/signalement/view/information/information-foyer.html.twig` on les englobe dans un id css que l'on pourra ciblé.
```twig
<div id="signalement-title-container">
    {% include 'back/signalement/view/header/_title.html.twig' %}
</div>
```
```twig
<div id="signalement-information-foyer-container">
    {% include 'back/signalement/view/information/information-foyer.html.twig' %}
</div>
```

Enfin on modifie la réponse du controller pour retourner le tableau JSON. Ici on retourne l'indication de ne pas recharger la page, le message de succès, l'indication de refermer la modale et le nouveau contenu html des template préalablement séparés est ciblés.
```php
$flashMessages[] = ['type' => 'success', 'title' => 'Modifications enregistrées', 'message' => 'Les coordonnées du foyer ont bien été modifiées.'];
$htmlTargetContents = [
    [
        'target' => '#signalement-title-container',
        'content' => $this->renderView('back/signalement/view/header/_title.html.twig', ['signalement' => $signalement]),
    ],
    [
        'target' => '#signalement-information-foyer-container',
        'content' => $this->renderView('back/signalement/view/information/information-foyer.html.twig', ['signalement' => $signalement]),
    ],
];
return $this->json(['stayOnPage' => true, 'flashMessages' => $flashMessages, 'closeModal' => true, 'htmlTargetContents' => $htmlTargetContents]);
```
En cas d'erreur il suffit de retourner le message d'erreur avec l'indication de ne pas recharger la page.
```php
$flashMessages[] = ['type' => 'alert', 'title' => 'Erreur', 'message' => 'Le jeton CSRF est invalide. Veuillez actualiser la page et réessayer.'];
return $this->json(['stayOnPage' => true, 'flashMessages' => $flashMessages]);
```
⚠️ Si le contenu html rechargé contient des éléments donnant lieu a des interaction javascript il faut bien penser a ce que leur interraction soit géré via la délégation d'événements afin que les interactions continuent a fonctionner aprés la mise a jour sans rechargement de la page. Voir un cas concret dans l'exemple suivant.

## Message suite à la suppression d'un élément dans une liste filtrée et paginée : 
Exemple : Suppression d'une étiquette

Comme toujours la modale doit être englobé dans un `<div data-ajax-form>` afin qu'elle soit soumise en ajax

Ensuite on effectue un travail préparatoire pour séparer en template distincts les parties de la page contenant les données qui vont changer suite à notre action.
Ici il s'agit de `back/tags/_title-list-results.html.twig` et `back/tags/_table-list-results.html.twig` on les englobe dans un id css que l'on pourra ciblé.
```twig
<section class="fr-col-12 fr-py-5v" id="title-list-results">
    {% include 'back/tags/_title-list-results.html.twig' %}
</section>
```
```twig
<section class="fr-col-12 fr-pt-0 fr-px-5v" id="table-list-results">
    {% include 'back/tags/_table-list-results.html.twig' %}
</section>
```
Dans le formulaire soumis par la modale on ajoute un champ `search_params` qui contient la liste des paramètre de l'url (recherche, pagination) qui permettront au controller de renvoyer la version du html actualisé avec la prise en compte de ses paramètre initiaux.
On s'assure aussi que le formulaire contient l'attribut `data-submit-type="formData"` (dans le cas inverse la soumission se fait sous la forme d'un payload json et le paramètre `search_params` sera ignoré.
```twig
<form method="POST" action="{{ path('back_tags_delete') }}" id="form-delete-tag-{{ tag.id }}" data-submit-type="formData">
    <input type="hidden" name="tag_id" value="{{ tag.id }}">
    <input type="hidden" name="_token" value="{{ csrf_token('tag_delete') }}">
    <input type="hidden" name="search_params" value="{{ app.request.query.all|url_encode }}">
</form>
```






