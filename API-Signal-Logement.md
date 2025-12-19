# API Signal Logement
📎 Documentation : https://bo.signal-logement.beta.gouv.fr/api/doc 

## 🧑‍🔬 Recommandation en environnement demo

Créer un compte responsable territoire directement depuis le BO afin de rendre les tests plus concrets et donner de l'autonomie aux utilisateurs d'API.

Les mots de passe devront être partagé par le service https://vaultwarden.incubateur.net/

## 🛠️ Création utilisateur API 

### Créer un utilisateur 
Depuis le Back-Office, accéder au menu :
1. Accueil → Outils SA → Liste des utilisateurs API

2. Cliquer sur « Ajouter un utilisateur API ».

3. Renseigner l’adresse e-mail de l’utilisateur.

4. Valider la création de l’utilisateur.
   Un mot de passe est généré automatiquement et affiché dans un message flash.

### ⚠️ Point de vigilance support

* Le mot de passe est affiché une seule fois.
* Il n’est ni stocké ni récupérable ultérieurement.
* Doit impérativement être conserver afin de le transmettre via vaultwarden.

👉 En cas de perte du mot de passe, aucune réinitialisation n’est possible :
la seule solution consiste à supprimer l’utilisateur API et en créer un nouveau.

## 🛠️ Gestion des permissions
1. Sur la liste des utilisateurs API, cliquer sur le bouton d'action
2. Attribuer les permissions à l’utilisateur API :
* soit en sélectionnant un ou plusieurs partenaires.
* soit en sélectionnant un ou plusieurs groupes de partenaires.

ℹ️ Il est possible d’associer plusieurs partenaires et/ou groupes à un même utilisateur API.

## ⚠️ Partager le mot de passe de manière sécurisé

Générer un lien sécurisé sur https://vaultwarden.incubateur.net afin de partager le mot de passe  

1. Aller sur https://vaultwarden.incubateur.net/#/sends
2. Cliquer sur **Nouveau Send** en donnant un nom lisible pour identifier le partage.
3. Cocher **Texte** pour puis coller **le mot de passe** généré depuis la console.
4. Cocher la case **Lors de l'accès à ce Send, masquer le texte par défaut**
5. Définisser les options suivantes :  
   * **Date de suppression** _(valeur : 1 semaine après la date de création)_
   * **Date d’expiration (optionnel)** _(ex: 48h, privilégier un partage entre lundi et jeudi)_
   * **Nombre maximum d’accès (optionnel)** _(ex : 1, si 1 ne mettre personne en copie)_
