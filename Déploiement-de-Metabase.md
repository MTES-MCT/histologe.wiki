# Installation de Metabase

Metabase est installé sur Scalingo grâce à un buildpack fourni par Scalingo.

Suivre les instructions du readme : `https://github.com/Scalingo/metabase-scalingo`

# Mise à jour de Metabase

Les informations de mise à jour sont disponibles sur [ce lien](https://github.com/Scalingo/metabase-scalingo).

Elles sont copiées ci-dessous en cas de perte du lien.

## Résumé du 21/01/2025

To upgrade to the latest version of Metabase, you only need to redeploy it, this will retrieve the latest version avaible on [the Metabase buildpack](https://github.com/metabase/metabase-buildpack).

Lancer la commande : 

`scalingo --app histologe-metabase deploy https://github.com/Scalingo/metabase-scalingo/archive/refs/heads/master.tar.gz `