# Sites Conformes – Mise à jour et déploiement

Notre site est basé sur [sites-conformes](https://github.com/numerique-gouv/sites-conformes).
Le dépôt [MTES-MCT/signal-logement-sites-conformes](https://github.com/MTES-MCT/signal-logement-sites-conformes) est un simple **passe-plat** : on n'y fait aucune modification, on y reprend les branches de sites-conformes à l'identique, puis on déploie sur Scalingo.

## Les remotes

| Remote            | URL                                                                | Usage                                  |
|-------------------|--------------------------------------------------------------------|----------------------------------------|
| `sites-conformes` | `https://github.com/numerique-gouv/sites-conformes.git`            | Récupérer les mises à jour (lecture seule) |
| `origin`          | `https://github.com/MTES-MCT/signal-logement-sites-conformes.git`  | Notre dépôt de référence               |
| `scalingo`        | `git@ssh.osc-fr1.scalingo.com:<nom-app-scalingo>.git`              | Déploiement                            |

## Les branches

| Branche      | Copie de                     | Rôle                                   |
|--------------|------------------------------|----------------------------------------|
| `main`       | `sites-conformes/main`       | Développement                          |
| `production` | `sites-conformes/production` | Version stable, **c'est elle qu'on déploie** |

## Workflow

```
sites-conformes (numerique-gouv)
        │
        │ git pull --ff-only sites-conformes
        ▼
   Dépôt local  ──── git push origin ────►  GitHub (MTES-MCT/signal-logement-sites-conformes)
        │
        │ git push scalingo production:main
        ▼
     Scalingo
```

## Installer le dépôt en local (première fois)

```bash
git clone https://github.com/MTES-MCT/signal-logement-sites-conformes.git
cd signal-logement-sites-conformes
git checkout production
git remote add sites-conformes https://github.com/numerique-gouv/sites-conformes.git
scalingo --app <nom-app-scalingo> git-setup
git remote -v   # vérifier les 3 remotes
```

## Mettre à jour depuis sites-conformes

```bash
git checkout main
git pull --ff-only sites-conformes main

git checkout production
git pull --ff-only sites-conformes production

git push origin main production
```

`--ff-only` garantit qu'on reprend les branches de sites-conformes à l'identique. Si la commande échoue, c'est que notre branche a divergé (un commit a été ajouté de notre côté par erreur) : ne pas forcer, en parler à l'équipe.

## Déployer

⚠️ Scalingo déploie uniquement ce qui arrive sur **sa** branche `main`. On y envoie donc notre branche `production` :

```bash
git checkout production
git push scalingo production:main
```

Un simple `git push scalingo main` déploierait la branche de **développement**.
