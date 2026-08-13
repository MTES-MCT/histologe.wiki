## 🔄 Synchronisation Metabase Scalingo via Scaleway Job

> [!NOTE]  
> Suite à la PR [[TECH] Stabiliser le fonctionnement de la synchro metabase #5212
](https://github.com/MTES-MCT/histologe/pull/5212)


Cette documentation décrit la mise en place d’un [serverless job](https://www.scaleway.com/en/docs/serverless-jobs/quickstart/) y permettant de déclencher, via la [CLI Scalingo](https://doc.scalingo.com/tools/cli/start), un script de synchronisation de données exécuté sur l'application preprod.

Le job est conçu pour :
* être sécurisé [(IAM applicatif)](https://www.scaleway.com/fr/iam/)
* versionné sur l'infra scaleway [(image Docker)](https://www.scaleway.com/en/container-registry/)
* faible coût [(exécution courte, 1 fois par jour)](https://www.scaleway.com/en/pricing/serverless/#serverless-jobs)

### 🧱 Architecture globale

```
[ Local ]
   |
   | docker build / tag / push
   v
[ Scaleway Container Registry ]
   |
   | pull image (versionnée)
   v
[ Scaleway Serverless Job ]
   |
   | container execution
   v
[ Scalingo CLI ]
   |
   | API call
   v
[ Scalingo App (histologe-preprod) ]
   |
   | sync script
   v
[ Metabase ]
```

### 🔐 1. Création de l’IAM applicatif (Scaleway)

**Objectif**

Créer une identité non liée à un utilisateur humain, dédiée aux jobs automatisés.

**Étapes**

* Aller dans Scaleway Console → IAM
* Créer une Application
     * Nom : signal-logement-jobs
* Générer une clé API
* Conserver access key et secret key
* Appliquer les privilèges nécessaire (IAM → Onglet Groupes & Policies)
     * Règle 1 : `ContainerRegistryFullAccess` sur l'application `signal-logement`

### 📦 2. Container Registry : namespace & image

**Objectif**

Le **Container Registry** est le service qui permet de stocker, versionner et distribuer notre image Docker utilisé par le job de synchro, il joue le rôle point de passage entre la phase de build et la phase d'éxécution.

Un **namespace** dans un **Container Registry** est un espace de rangement logique qui permet de regrouper, organiser des images Docker

**Étapes**

* Aller dans Containers → Container Registry → Créer un namespace:
    * Nom : signal-logement
    * Visibilité : Privée
    * Région : PAR
* Tester l'authentification au registry

_`SCW_SECRET_KEY` est à récupérer dans le coffre fort_

```
export SCW_SECRET_KEY=XXXXXXXXXXXXXXXXXXXXXX
```

```
docker login rg.fr-par.scw.cloud/signal-logement \
  -u nologin \
  --password-stdin <<< "$SCW_SECRET_KEY"

```
_Login succed_


### 🐳 3. Image Docker du job Scalingo

**Objectif**

Fournir une image Docker exécutable et versionnée pour déclencher la synchronisation Metabase via Scalingo.

**Arborescence**

```
app-signal-logement/
└── .docker/
    └── scalingo-job/               # Image Docker du job de synchronisation Metabase
        ├── Dockerfile          # Image Docker exécutée par le Serverless Job Scaleway
        └── sync-db.sh          # Script de synchronisation des données vers Metabase
```

### 🏗️ 4. Build, tag et push de l’image Docker

**Objectif**

Le projet fournit des tâches Makefile prêtes à l’emploi pour construire, tester et publier l’image Docker du job de synchronisation vers le registry Scaleway.

**Description**

Ces commandes permettent de : 
* construire l’image en local `make scalingo-job-build`
* la tester avant publication `make scalingo-job-run`
* la versionner correctement `make scalingo-job-tag METABASE_SYNC_IMAGE_VERSION=1.0.x`
* puis la pousser vers le Container Registry Scaleway `make scalingo-job-push METABASE_SYNC_IMAGE_VERSION=1.0.x`

Pour simplifier le processus, une commande unique permet d’effectuer le tag et le push en une seule étape :

`make scalingo-job-release METABASE_SYNC_IMAGE_VERSION=1.0.x`


**⚠️ Vérification de la dernière version avant publication**

Avant de tagger et pousser une nouvelle image, vérifier la dernière version déjà présente sur le Container Registry.

👉 Cela permet de : 
* éviter d’écraser une version existante
* conserver un historique des releases
* garantir la traçabilité des exécutions en production

**🧠 Résumé du workflow**

```
make scalingo-job-build
        ↓
make scalingo-job-run (optionnel)
        ↓
make scalingo-job-release METABASE_SYNC_IMAGE_VERSION=1.0.x
```

### 🔎 5. Vérification de la publication de l’image dans le Container Registry

Après le push de l’image Docker, vérifier que l’image et son tag sont bien présents dans le Container Registry Scaleway.

🔍 Via la console Scaleway
* Aller dans Scaleway Console
* Ouvrir Container Registry
* Sélectionner le namespace signal-logement
* Ouvrir l’image concernée (ex. scalingo-sync-silo-metabase)
* Vérifier la présence du tag (ex. 1.0.0)

### 🕒 6. Création du Job Scaleway

**Objectif**

Créer un Serverless Job Scaleway qui exécute l’image Docker publiée dans le Container Registry afin de déclencher automatiquement (cron) la synchronisation Metabase via la CLI Scalingo.

**Etapes**

* Aller dans Serverless Compute → Jobs → Créer un job 
* Le formulaire possède trois sections minimum à remplir : 
   * Namespace et image 
   * Ressources allouées
   * Planification 
* Variable d'environnement du job
  * `SCALINGO_API_TOKEN`
  * `METABASE_SYNC_SCALINGO_APP`

_Copie d'écran créer un job _

<img width="911" height="834" alt="image" src="https://github.com/user-attachments/assets/4439e7f9-46cf-4964-acaa-7c3fe005dbc7" />


**⏱️ Ressources recommandées**

Pour une exécution 1 fois par jour avec un traitement qui doit durer quelques secondes (tout le travail se fait sur scalingo), pas besoin de prévoir beaucoup de ressources :

* Mémoire : 256 Mo (ou 512 Mo pour plus de confort)
* CPU : 140 mVCPU (ou 280 mVCPU)

### 📈 7. Monitoring
**Objectif**

Assurer le suivi de l’exécution du Job Scaleway afin de vérifier que la synchronisation s’exécute correctement

**Etapes**

* Aller dans Serverless Compute → Jobs → Vue d'ensemble
<img width="964" height="225" alt="image" src="https://github.com/user-attachments/assets/4d390fce-9879-4ac4-88ab-df68dd906ddd" />

## 💾 Synchronisation base de données (Review app)

Voici les étapes à effectuer afin de que le script de synchronisation puisse s'exécuter
### 🔑 Générer un token API

Générer un token d'api sur la page https://dashboard.scalingo.com/account/tokens conserver le afin de l'affecter à la valeur de la variable d'environnement `DUPLICATE_API_TOKEN`

### ➕ Ajouter les variables d’environnements à votre review-app

Se référer à l'environnement de pre-production en cas de doute.

| Variable d'environnement         | Description            |
|------------------------------------------|------------------------------|
| RUN_SYNC_DB               |  Permet d’exécuter le script                |
| DUPLICATE_ADDON_KIND      | Permet de définir le type d'addon scalingo            |
| DUPLICATE_API_TOKEN       | Token d’autorisation  d'API Scalingo  (doit être généré sur un compte ayant accès au projet)           |
| DUPLICATE_SOURCE_APP      | L'application source ou il faudrait aller chercher un backup de base donnée                |
| DATABASE_USER             | User de la base de donnée cible               |
| DATABASE_PASSWORD         |   Mot de passe de la base de données cible                           |
| DATABASE_HOST             |  Nom d'hôte de la base de données cible                            |
| DATABASE_PORT             |  Port de la base de données cible                            |
| DATABASE_NAME             |  Nom de la base de données cible                            |


```
RUN_SYNC_DB=1
DUPLICATE_ADDON_KIND=mysql
DUPLICATE_SOURCE_APP=
DUPLICATE_API_TOKEN=
DATABASE_USER=
DATABASE_PASSWORD=
DATABASE_HOST=
DATABASE_PORT=
DATABASE_NAME=
```

### 🏃 Exécuter le script depuis un terminal en local

```bash
scalingo -a histologe-preprod-pr2066 run sh /app/scripts/sync-db.sh
```

## 📚 PR associées
- [[TECH] Mise à jour image docker scalingo-sync-silo-metabase](https://github.com/MTES-MCT/histologe/pull/5614)
   * Mise à jour scalingo CLI
