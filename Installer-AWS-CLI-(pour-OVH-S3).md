Pour envoyer des fichiers sur OVH Cloud, la CLI AWS est nécessaire.

# Vérifier l'installation

```bash
$ aws --version
aws-cli/1.25.61 Python/3.8.16 Linux/5.15.0-56-generic botocore/1.27.60
```

Attention : une version trop avancée (v2 ou v1.44) ne fonctionne pas. Fonctionne au moins jusqu'en 1.32.0

# Installation

## Pour Linux

1/ Installer `pipx`

2/ Installer le plugin awscli-plugin-endpoint : `pipx inject awscli awscli-plugin-endpoint`

3/ Installer awscli via pipx : `pipx install awscli==1.32.0 --force`

[Documention installation AWS CLI](https://docs.ovh.com/fr/storage/object-storage/s3/getting-started-with-object-storage/)

# Configuration

Vérifier le fichier de configuration `cat ~/.aws/config`

```bash
[plugins]
endpoint = awscli_plugin_endpoint

[profile default]
region = /!\ A DEFINIR /!\
s3 =
  endpoint_url = /!\ A PRENDRE SUR VAULT /!\
  signature_version = s3v4
  max_concurrent_requests = 20
  payload_signing_enabled = false
s3api =
  endpoint_url = /!\ A PRENDRE SUR VAULT /!\
```

Vérifier les credentials `cat ~/.aws/credentials`

```bash
[default]
aws_access_key_id = /!\ A PRENDRE SUR VAULT /!\
aws_secret_access_key = /!\ A PRENDRE SUR VAULT /!\
```