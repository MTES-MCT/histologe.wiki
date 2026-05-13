## 🔥 Déploiement
Scalingo est utilisé pour gérer les déploiements Histologe

### 💡Prérequis
#### 📝 Droits
Pour pouvoir faire un déploiement, vous devez au préalable être rajouté dans l'organisation github et scalingo par un membre de l'équipe.

#### 🚨 Gestion du worker pendant le déploiement 🚨
_Exemple d'erreur au déploiement d'une tache asynchrone_

<img width="711" height="269" alt="image" src="https://github.com/user-attachments/assets/e28d6742-748c-4fca-8dd4-3a2a06abfa4a" />

Afin d’éviter toute erreur de traitement du worker pendant le déploiement, il est nécessaire de stopper temporairement le worker.

Les messages continueront à s’accumuler dans la file sans être traités.

Une fois le déploiement terminé, redémarrez le worker pour reprendre le traitement normal des messages : 

1. Aller sur l'application de prod sur le tableau de bord scalingo
2. Se rendre sur l'onglet _Ressources_
3. Sur le container worker, stopper ou démarrer le container 
<img width="351" height="162" alt="image" src="https://github.com/user-attachments/assets/3aa947a9-65a0-4b82-94c7-ef56fbf7a123" />


### ⚙️ Staging
Le projet est automatiquement déployé lorsqu'une pull request est mergée sur la branche **develop** et **l'intégration continue est validée**.

Le suivi du déploiement se fait sur la plateforme scalingo

Cliquer sur _histologe-staging_ puis l'onglet _Déploiement_

Si besoin de jouer une commande sur la staging : 
```
scalingo -a histologe-staging run php bin/console app:nom-commande-a-jouer
```

### 🚀 Production

#### 🤓 Remarque sur le système de numérotation des tags/releases
Le système de numérotation de version utilisé est des plus classiques : MAJOR.MINOR.PATCH, voici une brève description de comment elle est utilisée chez Histologe.

> La _MAJOR_ version est utilisée lorsqu'il y a des changements importants dans l'application qui peuvent nécessiter des mises à jour importantes dans les systèmes utilisant l'application.

> La _MINOR_ version est utilisée lorsqu'une nouvelle fonctionnalité est ajoutée à l'application.

> La _PATCH_ version est utilisée lorsqu'une modification est apportée à l'application pour corriger un bogue ou apporter une amélioration.

##### :warning: Nous avons remarqué que les PR de review_app vers main étaient mergées automatiquement lorsqu'on suit la procédure suivante. Donc faire attention, et éventuellement fermer ces review apps avant de faire la mise à jour.

La mise en production est faite par un membre de l'équipe depuis son poste en mergeant develop vers main.

Une fois les mises à jour poussées vers main, le déploiement se fait automatiquement.

🔧 1. Mise à jour de la branche locale `develop`

```bash
$ git checkout develop
$ git pull origin develop
```

🔧 2. Mise à jour de la branche locale `main`

```bash
$ git checkout main
$ git pull origin main
```

🔧 3. Merger `develop` dans `main`

```bash
$ git checkout main
$ git merge develop
```

🔧 4. Pousser les mises à jour depuis `main`

```bash
$ git push origin main
```

Le projet est automatiquement déployé lorsque **l'intégration continue est validée**.

![image](https://github.com/MTES-MCT/histologe/assets/5757116/e3b66b9f-ba9f-478a-8a3b-e1002f8953d1)

Le suivi du déploiement se fait sur la plateforme scalingo

Cliquer sur _histologe_ puis l'onglet _Déploiement_

![image](https://github.com/MTES-MCT/histologe/assets/5757116/cbcd74a2-5f42-4e15-8ba6-f4ee7951359e)

### 📚 Publication de la release note

Nous utilisons les tags pour marquer la version de l'application. 

Consultez la liste des tags afin de créer le tag de la prochaine version
https://github.com/MTES-MCT/histologe/tags

🔧 1. Créer un tag de release depuis `main`

```bash
$ git tag 1.7.4
$ git push origin 1.7.4
```

🔧 2. Créer une release à partir du tag

🔧 3. Cliquer sur [Releases](https://github.com/MTES-MCT/histologe/releases)

🔧 4. Créer une release à partir du tag précédemment crée en cliquant [Draft a new release](https://github.com/MTES-MCT/histologe/releases/new)

🔧 5. Générer la release note afin de récupérer les titres des pull request et faire les modifications nécéssaires en vous basant sur les précédentes releases.

Exemple: Template actuel
```
# :rocket:  1.7.3 (2023-03-30)
## Features
* [Performance] Revoir la récupération des notifications [#972](https://github.com/MTES-MCT/histologe/issues/972)
* [Performance] Revoir implémentation technique export [#971](https://github.com/MTES-MCT/histologe/issues/972)

## Bug fixes
* Correction du parcours dans l'édition de signalement [#1122](https://github.com/MTES-MCT/histologe/pull/1122)
* [BO- Export données] -Erreur si Filtre Etiquette #508 

**Full Changelog**: https://github.com/MTES-MCT/histologe/compare/1.7.2...1.7.3
```
🔧 6. Informer l'équipe en collant la release note sur le channel mattermost [histologe---dev-et-ux](https://mattermost.incubateur.net/betagouv/pl/uthpjhq7zigd3c1arb1j1kzucc)

🔧 7. Dans le backlog, créer un nouveau [milestone](https://github.com/MTES-MCT/histologe/milestones) (s'il n'existe pas déjà) avec le numéro de version, [`v1.7.3`](https://github.com/MTES-MCT/histologe/issues?q=is%3Aissue+is%3Aclosed+label%3Av1.7.3), l'attribuer aux tickets effectués et les fermer (ils passeront en `Prêt à déployer` automatiquement, et on peut ensuite les passer tous au status `En prod` ici https://github.com/orgs/MTES-MCT/projects/39/views/3)

🔧 8. Dans le fil créé ci-dessus sur Mattermost, tagger toutes les personnes qui ont de la documentation à faire (en fonction du tag "MAJ Documentation" sur les tickets)

🔧 9. Si certains tickets sont tagués "Comm SISH", faire un mail pour prévenir Jean-Marc

### :abacus: Commandes

Vérifier avec l'équipe technique s'il y a des commandes à jouer.

```
scalingo -a histologe run php bin/console app:nom-commande-a-jouer
```
:warning: penser à le faire aussi sur la démo si nécessaire (la staging normalement ça a du être fait en amont des tests)

### Variables d'environnement

Vérifier avec l'équipe technique s'il y a des variables d'environnement à ajouter ou à supprimer sur scalingo

:warning: penser à le faire aussi sur la démo (la staging normalement ça a du être fait en amont des tests)

### Suivi de la MEP
Faire un tour sur la plateforme pour vérifier les nouvelles fonctionnalités
Vérifier s'il y a des erreurs sur Sentry dans les heures qui suivent

### 📊 Metabase 

_(Notifier l'équipe avant de lancer une synchro manuelle ou attendre le lendemain)_

Si la release contient des migrations avec renommage de colonnes, lancer une synchronisation de la base de données sur Scaleway afin d’éviter de casser les dashboards Metabase

Une fois la synchronisation terminée dans Metabase :

1. Cliquer sur Paramètres
1. Aller dans Réglages administrateur
1. Cliquer sur Supprimer les valeurs mises en cache
1. Cliquer sur Synchroniser le schéma de la base des données

 

## 🔧 Opération de maintenance

L'activation du mode maintenance peut être nécessaire dans deux contextes : 
* Lors de problèmes indépendants de notre volonté tels que des dysfonctionnements au niveau de l'infrastructure, gérés par des fournisseurs tiers, qui ont un impact majeur sur l'expérience utilisateur.

  * https://scalingostatus.com/
  * https://public-cloud.status-ovhcloud.com/
  * https://www.githubstatus.com/
  * https://status.brevo.com/ 

* Peut également être activé pour préparer une mise à jour majeure de la plateforme. En mettant le site en mode maintenance, nous assurons la sécurité des opérations en limitant l'accès pendant la durée de l'intervention, minimisant ainsi tout impact sur l'expérience utilisateur.
![image](https://github.com/MTES-MCT/histologe/assets/5757116/2a9e1af1-c79e-4d49-8fd9-e6d21ca01a8b)

Pour les mises à jour majeure, il est nécessaire d'informer avant d'activer le mode maintenance en activant la bannière de maintenance avec un message approprié

Voici les variables d’environnements permettant de gérer ces opérations

| Variable                      | Description                                                                                                        |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `MAINTENANCE_BANNER_ENABLE`   | Activation de la bannière de maintenance. Mettez à `1` pour activer et à `0` pour désactiver.                    |
| `MAINTENANCE_BANNER_MESSAGE`  | Message affiché dans la bannière de maintenance. Indiquez le message prévu lors de l'opération de maintenance.     |
| `MAINTENANCE_ENABLE`          | Activation de la maintenance. Mettez à `1` pour activer et à `0` pour désactiver. (Accès limité à la plateforme, seul les super admin pourront déposer un formulaire et se connecter au BO)                                 |

## 🕸️ Infrastructure
L'infrastructure d'un environnement est déployée et gérée par Scalingo et s'articule comme suit :

* Le [buildpack PHP](https://doc.scalingo.com/languages/php/start) orchestre un conteneur appelé `web` qui contient :
  * Le serveur PHP qui fait tourner l'application Symfony.
  * Un Nginx placé devant le serveur PHP. On peut [modifier la configuration Nginx](https://doc.scalingo.com/languages/php/start#buildpack-custom-configuration).
* Le serveur PHP communique avec la base de données [MySQL](https://www.mysql.com/).
* Le serveur PHP communique avec la base de données [Redis](https://redis.io/), notamment pour le stockage des sessions utilisateurs et le cache
* Le serveur PHP communique avec des services tiers :
  * [API Adresse](https://adresse.data.gouv.fr/) : géocodage d'adresses.
  * [Sentry](https://sentry.io/) : collecte et analyse des erreurs applicatives et les performances (apm)
  * [Matomo](https://matomo.org/) : collecte et analyse de données de trafic utilisateur.
  * [OVH Object Storage S3](https://www.ovhcloud.com/fr/public-cloud/object-storage) : stockage des fichiers
  * [Esabora](https://esabora.com/): Gestion des dossiers partenaires
  * [Koumoul Open data](https://opendata.koumoul.com/) : collecte les informations DPE
  * [Openstreetmap](https://www.openstreetmap.org/): Cartographie
  * [Brevo](https://landing.brevo.com/fr/): envoi de mail transactionnel
 

Diagramme: 

![image](https://github.com/MTES-MCT/histologe/assets/5757116/4feb23ba-1aa4-4d14-85f9-7862abc6456b)
