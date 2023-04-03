L'ouverture d'un territoire sur la plateforme Histologe nécessite un import de la grille d'affectation.

> N.B: Effectuer cette opération sur l'environnement pre-production avant de l'effectuer sur l'environnement de production


## Téléchargement de la grille
* Télécharger la grille d'affectation depuis la google sheet `0.Déploiement HISTOLOGE.xlsx` au format CSV et la déposer sur le dossier de votre projet histologe `data/grid-affectation` en respectant la nomenclature suivante: `grille_affectation_[code_territoire_2_chiffre].csv`

    * > Exemple: data/grid-affectation/grille_affectation_07.csv pour le territoire de l'Ardèche.


## Pré-requis
> Cette étape de pré-requis est temporaire mais doit nécessiter le traitement de ce ticket. 
https://github.com/MTES-MCT/histologe/issues/842

### Nettoyage csv

#### 1. Suppression de la première ligne

Supprimer la première ligne vide du CSV puis enregistrer à nouveau
![image](https://user-images.githubusercontent.com/5757116/229451308-bbdbb178-fe20-4bf4-b598-23bba7840205.png)

#### 2. Déplacement des colonnes

Les colonnes doivent être mises dans un ordre afin que la commande puisse traiter la grille

| Institution | Partenaire | Codes insee |  E-mail d'équipe | Rôle | Prénom | Nom | E-mail |
|-------------|------------|-------------|------------------|------|--------|-----|--------|

#### 3. Revue des valeurs de colonne 

##### Colonne n°2: `Partenaire`

* Si l’institution est un partenaire alors laisser la colonne vide
* Si l'institution est une commune alors écrire `commune`

##### Colonne n°4: `E-mail d'équipe`:
Vérifier que les emails de partenaires sont unique.

Si ce n'est pas le cas, faites le remonter à l'équipe déploiement.


##### Colonne n°5 `Rôle`:

Vérifier que les rôles `Responsable Territoire` et `Utilisateur` ont bien été attribué. L'orthographe des rôles et la casse doivent être respectées.

Il est important d'avoir un/des responsable(s) territoire pour la bonne gestion du territoire et en général c'est la DDT 

Si ce n'est pas le cas, faites le remonter à l'équipe déploiement.

##### Colonne n°8 `E-mail`:

Vérifier que les emails utilisateur sont unique et que ce n'est pas e-mail partenaire

Si ce n'est pas le cas, faites le remonter à l'équipe déploiement.

### Pensez à bien sauvegarder vos mises à jour.

### AWS client S3
Vérfier que le client aws S3 est bien installé

```bash
$ aws --version
aws-cli/1.25.61 Python/3.8.16 Linux/5.15.0-56-generic botocore/1.27.60
```
[Documention installation AWS CLI](https://docs.ovh.com/fr/storage/object-storage/s3/getting-started-with-object-storage/)


## Téléversement de la grille

### Effectuer la procédure en local dans un premier temps, puis en préprod en définissant le BUCKET de la preprod

1. Ouvrir un terminal depuis le projet Histologe

2. Définir variable d'environnement du bucket
```bash
$ export BUCKET_URL=my-bucket-name
```
Il s'agit dans le projet de la variable d'environnement `S3_BUCKET` de `.env.local`


3. Exécuter la commande ci dessous afin de déposer le fichier CSV dans le bucket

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

### Si tout est OK, téléverser la grille en mettant à jour la variable d'environnement et exécuter la commande en production
