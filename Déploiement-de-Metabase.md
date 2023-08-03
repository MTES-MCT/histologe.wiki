# Installation de Metabase

Metabase est installé sur Scalingo grâce à un buildpack fourni par Scalingo.

L'outil est directement lié à une base de données.

# Mise à jour de Metabase

Les informations de mise à jour sont disponibles sur [ce lien](https://github.com/Scalingo/metabase-scalingo).

Elles sont copiées ci-dessous en cas de perte du lien.

## Copie du 03/08/2023

To upgrade to the latest version of Metabase, you only need to redeploy it, this will retrieve the latest version avaible on [the Metabase buildpack](https://github.com/metabase/metabase-buildpack).
Updating After Deploying Using Scalingo's One-click Button

### If you deployed your Metabase instance via our One-click button, you can update it with the following command:

`$ scalingo --app my-metabase deploy https://github.com/Scalingo/metabase-scalingo/archive/refs/heads/master.tar.gz`

### Updating After Deploying Using Scalingo's Command Line Tool

```
$ cd metabase-scalingo
$ git pull origin master
$ git push scalingo master
```