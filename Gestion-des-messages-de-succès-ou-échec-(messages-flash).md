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

