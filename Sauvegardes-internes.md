Un disque dur est mis à disposition pour sauvegarder les fichiers Histologe et Stop Punaises.
Les manipulations doivent être faites pour chacun des services une fois par semaine.

# Sauvegardes de base de données
* Se connecter sur Scalingo
* Exporter la base de données gzip
* Copier sur le disque dur

# Sauvegardes des fichiers
* Utiliser la cli aws pour copier les fichiers directement
* Se placer dans le dossier du disque dur
* Saisir la commande ci-dessous :
`aws s3 cp s3://URL / --recursive`