L'ouverture d'un territoire sur la plateforme Histologe nécessite un import de la grille d'affectation.

> N.B: Effectuer cette opération sur l'environnement pre-production avant de l'effectuer sur l'environnement de production


## Téléchargement de la grille
* Télécharger la grille d'affectation au format CSV et déposez le sur le dossier `data/grid-affectation` en respectant la nomenclature suivante: `grille_affectation_[code_territoire_2_chiffre].csv`

    * > Exemple: data/grid-affectation/grille_affectation_07.csv pour le territoire de l'Ardèche.


## Pré-requis

Vérfier que le client aws S3 est bien installé

```bash
$ aws --version
aws-cli/1.25.61 Python/3.8.16 Linux/5.15.0-56-generic botocore/1.27.60
```
[Documention installation AWS CLI](https://docs.ovh.com/fr/storage/object-storage/s3/getting-started-with-object-storage/)

Définir la variable d'environnement du bucket afin de pouvoir exécuter le script shell
```bash
$ export BUCKET_URL=my-bucket-name
```
Il s'agit dans le projet de la variable d'environnement `S3_BUCKET` de `.env.local`


## Téléversement de la grille
1. Supprimer la première ligne vide du CSV puis enregistrer à nouveau
1. Depuis un terminal, exécuter la commande ci dessous afin de déposer le fichier dans le service de stockage de fichier.

```bash
$ # ./scripts/upload-s3.sh grid [code_territoire_2_chiffres]
$ ./scripts/upload-s3.sh grid 07
```

## Import de la grille d'affectation
Depuis un terminal, exécuter la commande d'import en passant par la CLI Scalingo

```bash
# scalingo -a [nom_application] run php bin/console app:import-grid-affectation [code_territoire_2_chiffres]
$ scalingo -a histologe run php bin/console app:import-grid-affectation 07
```
```bash
-----> Connecting to container [one-off-1764]...  
-----> Process 'php bin/console app:import-grid-affectation 07' is starting...  

 [OK] 31 partner(s) created, 52 user(s) created                                 
                                                                                
 [OK] Ardèche has been activated                                                
                                                                                
```
## Ouverture du territoire confirmée
Une fois l'opération terminé, tous les utilisateurs du territoire reçoivent un e-mail d'invitation d'activation de compte.

Le support reçoit également un mail de confirmation

![image](https://user-images.githubusercontent.com/5757116/216337191-90677101-19aa-4238-be4d-154d3648b5f3.png)

