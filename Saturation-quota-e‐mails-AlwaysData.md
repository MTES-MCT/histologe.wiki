## 🎯 Contexte
Lorsque le quota disque est dépassé :
- Les emails sont **bloqués en file d'attente**
- AlwaysData envoie une alerte
- Suppression impossible depuis le webmail

<img width="989" height="1008" alt="alwaysdata" src="https://github.com/user-attachments/assets/f9a5e857-5e8c-4aab-86e3-b5c811d49f72" />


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
```
ls -al
ne-pas-repondre/
├── cur/ (mails lus)
├── new/ (mails non lus)
└── tmp/(temporaires)
```

### 4. Supprimer les emails 

* `rm -rf cur/* new/* tmp/*`

⚠️ Ne rien supprimer d'autre

### 5. Se connecter sur le webmail 
https://webmail.alwaysdata.com/

_Accès sur vault_

Vérifier que la boite est fonctionnel
