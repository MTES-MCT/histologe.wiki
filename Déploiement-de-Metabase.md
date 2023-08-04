# Installation de Metabase

Metabase est installé sur Scalingo grâce à un buildpack fourni par Scalingo.

Cloner le repository qui est ici : `https://github.com/Scalingo/metabase-scalingo`

Ajouter un alias `scalingo` qui pointe vers ce repository : `git@ssh.osc-fr1.scalingo.com:histologe-metabase.git`

L'outil est directement lié à une base de données.

# Mise à jour de Metabase

Les informations de mise à jour sont disponibles sur [ce lien](https://github.com/Scalingo/metabase-scalingo).

Elles sont copiées ci-dessous en cas de perte du lien.

## Copie du 03/08/2023

To upgrade to the latest version of Metabase, you only need to redeploy it, this will retrieve the latest version avaible on [the Metabase buildpack](https://github.com/metabase/metabase-buildpack).

### Updating After Deploying Using Scalingo's Command Line Tool

```
$ cd metabase-scalingo
$ git pull origin master
$ git push scalingo master
```