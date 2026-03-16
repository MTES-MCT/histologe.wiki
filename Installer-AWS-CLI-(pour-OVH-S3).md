Pour envoyer des fichiers sur OVH Cloud, la CLI AWS est nécessaire.

Attention : une version trop avancée (v2 ou v1.44) ne fonctionne pas. Fonctionne au moins jusqu'en 1.32.0

Pour Linux, installer via cette commande : `pipx install awscli==1.32.0 --force`

[Documention installation AWS CLI](https://docs.ovh.com/fr/storage/object-storage/s3/getting-started-with-object-storage/)

Vérifier le fichier de configuration `cat ~/.aws/config`

```bash
[plugins]
endpoint = awscli_plugin_endpoint

[profile default]
region = /!\ A DEFINIR /!\
s3 =
  endpoint_url = https://s3.gra.cloud.ovh.net
  signature_version = s3v4
  max_concurrent_requests = 20
  payload_signing_enabled = false
s3api =
  endpoint_url = https://s3.gra.cloud.ovh.net
```

Vérifier les credentials `cat ~/.aws/credentials`

```bash
[default]
aws_access_key_id = (sur vault)
aws_secret_access_key = (sur vault)
```