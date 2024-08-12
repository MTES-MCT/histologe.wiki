# Gérer mon profil utilisateur
[Le prototype](https://xd.adobe.com/view/16386013-8dac-45bf-ad9e-760d94c1612a-436b/screen/3cc7be23-f308-4e32-a66c-62124a3af09a) est disponible en ligne.

## Sommaire
- [Modifier mes infos](/MTES-MCT/histologe/wiki/Gerer-le-profil#modifier-mes-infos)
- [Modifier mon adresse email](/MTES-MCT/histologe/wiki/Gerer-le-profil#modifier-mon-adresse-email)
- [Modifier mon mot de passe](/MTES-MCT/histologe/wiki/Gerer-le-profil#modifier-mon-mot-de-passe)
- [Consulter les CGU](/MTES-MCT/histologe/wiki/Gerer-le-profil#consulter-les-cgu)

## Intro
- **Accès :** Depuis le BO, en cliquant sur le nom / prénom dans le menu
- **Prérequis** : Avoir un compte actif sur la plateforme avec le rôle agent ou supérieur.

![image](https://github.com/user-attachments/assets/ff75c042-0384-47fe-8341-5f51c97821d5)

## Modifier mes infos

![image](https://github.com/user-attachments/assets/0a3b40e0-ef15-4831-abce-c60e9e2c379c)

### User flow
1. Accéder à la page profil
2. Cliquer sur `Modifier mes infos`
3. Accéder à la modale
4. Modifier les infos dans le formulaire
	a. Avatar : facultatif. Photo au format PNG ou JPG, taille max 5Mo. Recoupée pour être carrée.
	b. prénom : champ obligatoire
	c. nom : champ obligatoire
5. Cliquer sur `Valider` 

**Erreurs possibles**
- Champ vide : `Ce champ est obligatoire.`
- Mauvais format photo : `Ce format n'est pas pris en charge. Veuillez choisir une photo au format PNG ou JPG, de 5Mo maximum.`

#### Conséquences
- Retour à la page profil avec le message succès `Les informations de votre profil ont bien été modifiées.`
- Les info sont MAJ sur : 
	- La page profil
	- Le menu du BO
	- Le tableau de bord
	- Dans les suivis des signalements
	- Dans les affectations
	- Sur la page du partenaire


## Modifier mon adresse email

![image](https://github.com/user-attachments/assets/6239eee3-96ff-4e8b-8c0c-7b1a4b5565d2)

### User flow
1. Accéder à la page profil
2. Cliquer sur `Modifier mon adresse email`
3. Accéder à la modale
4. Champ email obligatoire avec vérification sur le format
5. Cliquer sur `Valider` 
6. Nouvelle modale : renseigner le code de confirmation reçu par mail
7. Un e-mail de confirmation avec un code à 6 caractères est envoyé sur la nouvelle adresse mail
8. Le user renseigne le code dans la modale
![image](https://github.com/user-attachments/assets/877abeac-f910-4c5c-a170-cd79e817afe1)
9. L'adresse est validée 

**Erreurs possibles**
- Champ vide : `Ce champ est obligatoire.` 
- Mauvais format : `Veuillez saisir une adresse email au format adresse@email.fr.`

#### Conséquences
- Retour à la page profil avec le message succès `Votre adresse e-mail a bien été confirmée !`
- Les info sont MAJ sur : 
	- La page profil
	- Sur la page du partenaire

#### Email
Objet : `Histologe {{territoire}} - Confirmer votre adresse mail`

Corps : `Bonjour,`

`Voici le code de confirmation à renseigner pour confirmer votre adresse mail :`

`{{code}}`

`A bientôt sur Histologe !`

## Modifier mon mot de passe

![image](https://github.com/user-attachments/assets/74f4e0e6-cd16-4945-8f01-f346bb4750c5)

### User flow
1. Accéder à la page profil
2. Cliquer sur `Modifier mon mot de passe`
3. Accéder à la modale
4. Modifier les infos dans le formulaire
	a. Nouveau mot de passe : obligatoire. Le mot de passe doit contenir :  12 caractères, 1 majuscule, 1 minuscule, 1 chiffre, 1 caractère spécial     
	Le mot de passe doit être différent du mdp actuel
	b. Confirmer le nouveau mot de passe : obligatoire     
	Le mdp doit correspondre strictement à celui renseigné dans le champ "Nouveau mot de passe"
5. Cliquer sur `Valider` 

**Erreurs possibles**
- Champ vide : `Ce champ est obligatoire.` 
- Mot de passe identique à l'actuel : `Vous utilisez déjà ce mot de passe. Veuillez saisir un nouveau mot de passe.`
- Pas de correspondance : `Les mots de passes renseignés doivent être identiques.`
- Mauvais format : `Le mot de passe doit contenir : 12 caractères, 1 majuscule, 1 minuscule, 1 chiffre, 1 caractère spécial.`

#### Conséquences
- Retour à la page profil avec le message succès `Votre mot de passe a bien été modifié.`
- Le nouveau mot de passe est enregistré
- Un email de confirmation est envoyé

#### Email
Objet : `Histologe {{territoire}} - Mot de passe mis à jour !`

Corps : `Bonjour,`

`Votre mot de passe a bien été mis à jour sur Histologe. Vous pouvez dès à présent vous connecter en utilisant votre nouveau mot de passe.`

Bouton : `Me connecter à Histologe`     
`Si le bouton ne fonctionne pas, cliquez ici`

`A bientôt sur Histologe !`

## Consulter les CGU

![image](https://github.com/user-attachments/assets/e262617c-2291-4310-9550-8919411172a7)

### User flow
1. Accéder à la page profil
2. Cliquer sur `Consulter les CGU`
3. Accéder à la modale

Il s'agit du contenu [de cette page](https://histologe.beta.gouv.fr/cgu-agents) affiché dans une modale