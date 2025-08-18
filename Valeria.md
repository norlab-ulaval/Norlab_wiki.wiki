# Valeria

Ressources:
- `8xA100 80 Gb`
- `1xA100 40 Gb`

When you need exclusive access to these ressources, you can reserve them for a predetermined time slot by asking `info@valeria.science`.

For wandb.ai, be sure to add `module load httpproxy` to your script!

## Useful links

[Home page](https://valeria.science/accueil)

[Documentation](https://doc.s3.valeria.science/fr/index.html)

[JupyterHub](https://jupyter.valeria.science/hub/home)

See `public/exemples` on Valeria for examples.

Interactive session: `salloc --account=ul-val-prj-def-phgig4 --cpus-per-task=8 --time=1:00:00 --gres=gpu:a100:1 --partition=gpu`

## Setup

Start by signing in using your IDUL at [Créer un compte VALERIA](https://valeria.science/inscription).

You might need to email Valeria for collaborator status if you get errors.

**SSH accessible via ULaval's VPN**: `ssh <user>@login.valeria.science`

To add ssh keys, you must contact Valeria's support.

## Upload data

**You can read [Tutorial: Upload a dataset to VALERIA](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Tutorial%3A-Upload-a-dataset-to-VALERIA) for a more up to date guide on uploading data to VALERIA.**

Read [Résumé des caractéristiques du stockage Lustre et Objet (s3) de VALERIA](https://doc.s3.valeria.science/fr/stockage/general.html#resume-des-caracteristiques-du-stockage-lustre-et-objet-s3-de-valeria) to find what storage is the most adapted for your use case.

**We recommend to use Globus, and to store datasets in `projects/ul-val-prj-def-phgig4/`**.

### Upload data using Globus

Clone [willGuimont/docker-globus](https://github.com/willGuimont/docker-globus) and follow the instructions to run Globus in a Docker container, be sure to modify the volume to point to what you want to transfer.

Go to [Mes outils](https://valeria.science/portail/mes-outils), and start the Globus web client. You can then follow Valeria's documentation: [Procédure pour transférer vos fichiers avec Globus](https://docs.valeria.science/fr/globus.html).

Store datasets in `projects/ul-val-prj-def-phgig4/`.

### Upload data using rclone to S3 storage

Install `rclone`, then add the following to `.config/rclone/rclone.conf` 

```
[valeria]
type = s3
provider = Ceph
env_auth = false
access_key_id = <access key from valeria>
secret_access_key = <secret key from valeria>
endpoint = s3.valeria.science
acl = private
```

Validate it can access Valeria using `rclone size valeria:`

```bash
# Single file 
rclone copy my/local/file valeria:my/remote/folder
# Complete folder
rclone sync my/local/dataset valeria:my/remote/dataset
```

SSH to Valerian `ssh <user>@login.valeria.science`, run `val-generate-s3-config`, to have access to `rclone` from Valeria.

## Running

### Compute Canada

See [Compute Canada Quickstart](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Compute-Canada-Quickstart).

### With a Docker container

[Practical Singularity](https://www.youtube.com/watch?v=3C7OQSvsLq4)


