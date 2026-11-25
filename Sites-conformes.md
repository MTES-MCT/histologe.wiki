# Sites Conformes – Mise à jour et déploiement

Notre site est basé sur [sites-conformes](https://github.com/numerique-gouv/sites-conformes).
Le dépôt [MTES-MCT/signal-logement-sites-conformes](https://github.com/MTES-MCT/signal-logement-sites-conformes) est un simple **passe-plat** : on n'y fait aucune modification, on y reprend les branches de sites-conformes à l'identique, puis on déploie sur Scalingo.

## Les remotes

| Remote            | URL                                                                | Usage                                  |
|-------------------|--------------------------------------------------------------------|----------------------------------------|
| `sites-conformes` | `https://github.com/numerique-gouv/sites-conformes.git`            | Récupérer les mises à jour (lecture seule) |
| `origin`          | `https://github.com/MTES-MCT/signal-logement-sites-conformes.git`  | Notre dépôt de référence               |
| `scalingo`        | `git@ssh.osc-fr1.scalingo.com:<nom-app-prod>.git`                  | Déploiement de la **prod**                 |
| `scalingo-demo`   | `git@ssh.osc-fr1.scalingo.com:<nom-app-demo>.git`                  | Déploiement de la **démo**                 |

## Les branches

| Branche      | Copie de                     | Rôle                                   |
|--------------|------------------------------|----------------------------------------|
| `main`       | `sites-conformes/main`       | Développement                          |
| `production` | `sites-conformes/production` | Version stable, **c'est elle qu'on déploie** |

## Workflow

```
sites-conformes (numerique-gouv)
        │
        │ synchronisation automatique (GitHub Action d'histologe)
        ▼
GitHub (MTES-MCT/signal-logement-sites-conformes)
        │
        │ git pull  ← manuel, avant chaque déploiement
        ▼
   Dépôt local
        │
        ├── git push scalingo production:main       ──►  Scalingo prod
        └── git push scalingo-demo production:main  ──►  Scalingo démo
```

## Installer le dépôt en local (première fois)

```bash
git clone https://github.com/MTES-MCT/signal-logement-sites-conformes.git
cd signal-logement-sites-conformes
git checkout production
git remote add sites-conformes https://github.com/numerique-gouv/sites-conformes.git
scalingo --app <nom-app-prod> git-setup
scalingo --app <nom-app-demo> git-setup --remote scalingo-demo
git remote -v   # vérifier les 4 remotes
```

## Synchronisation automatique

Les branches `main` et `production` du dépôt passe-plat sont synchronisées automatiquement depuis sites-conformes par une GitHub Action du dépôt **histologe** :
[`.github/workflows/sites-conformes-sync.yml`](https://github.com/MTES-MCT/histologe/blob/main/.github/workflows/sites-conformes-sync.yml)

### Fonctionnement

- Exécution du **lundi au vendredi à 5h17 UTC**, ou manuellement : onglet *Actions* d'histologe → *Sites Conformes Sync* → *Run workflow*.
- Pour chaque branche (`main`, `production`), les nouveaux commits de sites-conformes sont poussés sur notre dépôt, **uniquement en fast-forward**.
- Le résumé de chaque exécution indique l'état des branches :
  - ✅ déjà à jour
  - ⬆️ mise à jour (ancien commit → nouveau commit)
  - ❌ a divergé : le job échoue et GitHub envoie un mail

⚠️ La synchronisation **ne déploie pas** sur Scalingo. Le déploiement reste manuel (voir [Déployer](#déployer)).

ℹ️ La synchronisation met à jour notre dépôt **sur GitHub**, pas les clones locaux : avant de déployer, toujours faire un `git pull` (voir [Déployer](#déployer), étape 1).

### Accès au dépôt passe-plat

Le workflow pousse sur le dépôt passe-plat grâce à une **deploy key** SSH :

| Élément | Emplacement |
|---|---|
| Clé publique | Dépôt passe-plat → *Settings → Deploy keys* → `sites-conformes-sync` (avec *Allow write access*) |
| Clé privée | Dépôt histologe → *Settings → Environments* → `sites-conformes-sync` → secret `SITES_CONFORMES_SYNC_DEPLOY_KEY` |

L'environnement `sites-conformes-sync` est limité à la branche `main` d'histologe : seul le workflow mergé peut lire la clé.

Pour remplacer la clé (en cas de fuite, par exemple) :

```bash
ssh-keygen -t ed25519 -C "sites-conformes-sync" -f sites-conformes-sync -N ""
```

1. Supprimer l'ancienne deploy key du dépôt passe-plat, puis ajouter le contenu de `sites-conformes-sync.pub` en cochant *Allow write access*.
2. Remplacer la valeur du secret `SITES_CONFORMES_SYNC_DEPLOY_KEY` par le contenu de `sites-conformes-sync` (lignes `BEGIN` / `END` comprises).
3. Supprimer les deux fichiers en local.

### Workflows de sites-conformes

Le dépôt passe-plat contient les workflows GitHub de sites-conformes (`.github/workflows/`). Ils sont **tous désactivés** dans l'onglet *Actions* du dépôt passe-plat, notamment parce que `cd-docker.yml` publierait une image Docker dans les packages de MTES-MCT.

⚠️ Si sites-conformes ajoute un **nouveau workflow**, il sera actif par défaut et se déclenchera lors de la synchronisation suivante. Penser à vérifier régulièrement l'onglet *Actions* du dépôt passe-plat et à désactiver tout nouveau workflow (*…* → *Disable workflow*).

## Déployer

⚠️ Scalingo déploie uniquement ce qui arrive sur **sa** branche `main`. On y envoie donc notre branche `production` (`production:main`). Un simple `git push scalingo main` déploierait la branche de **développement**.

### 1. Mettre son clone à jour

La synchronisation automatique met à jour notre dépôt GitHub, **pas les clones locaux**. Sans `git pull`, on redéploierait l'ancienne version.

```bash
git fetch --all --tags          # récupère origin, sites-conformes et leurs tags de version
git checkout production
git pull --ff-only origin production
```

### 2. Vérifier la version à déployer

```bash
git describe --tags production
```

Résultat attendu : un tag de version, par exemple `v4.4.0`.

### 3. Vérifier la version actuellement déployée

```bash
scalingo --app <nom-app-prod> deployments
```

Récupérer le commit du dernier déploiement réussi (colonne *Git Ref*), puis :

```bash
git describe --tags <commit>
```

### 4. Voir ce qui change

```bash
git log --oneline <commit>..production
```

Consulter aussi les [notes de version de sites-conformes](https://github.com/numerique-gouv/sites-conformes/releases) : nouvelles variables d'environnement à configurer sur Scalingo, étapes de migration…

### 5. Déployer la prod

```bash
git push scalingo production:main
```

Vérifier ensuite que le nouveau commit apparaît en tête de `scalingo --app <nom-app-prod> deployments`.

### 6. Déployer la démo

Même version que la prod, via le remote `scalingo-demo` :

```bash
scalingo --app <nom-app-demo> deployments   # version actuellement déployée (étapes 3 et 4)
git push scalingo-demo production:main
```

Vérifier ensuite que le nouveau commit apparaît en tête de `scalingo --app <nom-app-demo> deployments`.

## Dépannage : synchronisation manuelle

À utiliser uniquement si la synchronisation automatique échoue, ou pour forcer une mise à jour immédiate depuis son poste.

```bash
git checkout main
git pull --ff-only sites-conformes main

git checkout production
git pull --ff-only sites-conformes production

git push origin main production
```

Si `--ff-only` échoue, c'est que notre branche a divergé de sites-conformes (commit ajouté de notre côté par erreur, ou historique réécrit côté sites-conformes) : ne pas forcer, en parler à l'équipe.