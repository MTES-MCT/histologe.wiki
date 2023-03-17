Un disque dur est mis à disposition pour sauvegarder les fichiers Histologe et Stop Punaises.
Les manipulations doivent être faites pour chacun des services une fois par semaine.

## Sauvegardes de base de données
* Se connecter sur Scalingo
* Exporter la base de données gzip
* Copier sur le disque dur

## Sauvegardes des fichiers
* Utiliser la cli aws pour copier les fichiers directement
* Se placer dans le dossier du disque dur
* Saisir la commande suivante : `aws s3 cp s3://URL / --recursive`


## Automatisation
Un script est disponible permettant de faire les sauvegardes nécessaires et il est à déposer sur `~/histologe/scripts/local/backup.sh`

```bash
#!/bin/bash

source=[chemin absolu du projet histologe]
target_bdd=[chemin absolu disque dur]/BDD/
target_file=[chemin absolu disque dur]/FILES/
current_date=$(date +%Y-%m-%d)

touch backups-db.txt
echo "[Histologe] Downloading backup database..."
scalingo -a histologe --addon xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx backups > backups-db.txt
cat backups-db.txt
backup_id=$(grep -m 1 "done" backups-db.txt | awk '{print $2}')
echo "[Histologe] Select backup id: $backup_id"
scalingo -a histologe --addon xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx backups-download --backup "$backup_id"

echo "[Stop-punaises] Downloading backup stop-punaises database..."
scalingo -a stop-punaises --addon xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx backups > backups-db.txt
cat backups-db.txt
backup_id=$(grep -m 1 "done" backups-db.txt | awk '{print $2}')
echo "[Stop-punaises] Select backup id: $backup_id"
scalingo -a stop-punaises --addon xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx backups-download --backup "$backup_id"

echo "Moving backups to hard-disk..."
cd "$target_bdd"
mkdir -p "$current_date"
cd "$current_date"
target_folder=$target_bdd$current_date
mv $source*.tar.gz "$target_folder"

echo "[Stop-punaises] Downloading s3 bucket to hard-disk..."
aws s3 cp s3://xxxxxxxxxxxxxxxxxxxxxxxx/ $target_file"$current_date"/punaises --recursive

echo "[Histologe] Downloading s3 bucket to hard-disk..."
aws s3 cp s3://xxxxxxxxxxxxxxxxxxxxxxxx/ $target_file"$current_date"/histologe --recursive

```