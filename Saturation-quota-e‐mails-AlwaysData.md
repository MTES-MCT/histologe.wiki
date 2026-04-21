## 🎯 Contexte
Lorsque le quota disque est dépassé :
- Les emails sont **bloqués en file d'attente**
- AlwaysData envoie une alerte


## 🚨 Symptômes
- Emails non envoyés / en attente
- Message AlwaysData :
  > Your account is using more than the allocated quota which results in a significant blockage of emails queued for
- Boîte mail volumineuse côté serveur


## 🛠️ Solution (vider la boîte mail côté serveur)

### 1. Se connecter en SSH 

https://admin.alwaysdata.com/ssh/

_Les accès sont sur vault ainsi que la commande de connexion SSH_


### 2. Aller dans le répertoire de la boîte mail
- `ls -al ~/admin/mail/`
- `cd ~/admin/mail/[compte email]/ne-pas-repondre`

### 3. Vérifier le contenu
- `ls -al`

_Résultat (structure format maildir) :_
* cur/ : mails lus
* new/ : mails non lus
* tmp/ : temporaires

### 4. Supprimer les emails 

* `rm -rf cur/* new/* tmp/*`

### 5. Se connecter sur le webmail 
https://webmail.alwaysdata.com/

_Accès sur vault_

Vérifier que la boite est fonctionnel
