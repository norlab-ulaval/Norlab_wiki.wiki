The University provided access to cutting edge data storage and transfer solutions through the [VALERIA](https://valeria.science/a-propos) service. Most notably, professors have access to 6 Tb of [Amazon S3](https://aws.amazon.com/s3/) storage through VALERIA. This storage is ideal for managing datasets. In this tutorial, we will cover how to get access to this storage, upload data and eventually share datasets with the community.

*This guide was written by Dominic Baril, 2022*

# Getting access to the storage

* You will first need to [create a VALERIA account](https://valeria.science/inscription), and ask for your supervisor to give you access to the platform. 

* Once your account is created, you need to ask for permission to access to the storage. For example, François has a /norlab repository.

* You then need to configure your access to the storage. If you are on Ubuntu, the easiest client to configure is rclone. Follow the [steps shown on this page](https://doc.s3.valeria.science/fr/stockage/s3/clients/rclone.html) to configure it on your local computer. You will need to enter your access keys, which can be found on your [VALERIA dashboard](https://valeria.science/portail/mon-stockage). Once your rclone is configured to have access to VALERIA's S3 storage, you should see the following return when entering the `rclone config` command:

```
Current remotes:

Name                 Type
====                 ====
VALERIAS3            s3
```

# Uploading / Downloading datasets

* You can then use rclone commands to interact with the S3 storage. Refer to the [rclone documentation](https://rclone.org/docs/) for details on all possible commands. Here are some simple usefuls ones:

** [`rclone ls remote:path`](https://rclone.org/commands/rclone_ls/): List all directories / files in the S3 storage.

** [`rclone copy -P source:sourcepath dest:destpath`](https://rclone.org/commands/rclone_copy/): Copy local files into the S3 storage. Can also be used to download files directly from the storage.

** [`rclone move source:path dest:path`](https://rclone.org/commands/rclone_move/): Move contents of a directory to another on the S3 storage.

# Creating a link for anyone to download your dataset

* Once your files are uploaded in the S3 storage, you might want to create a link for quick remote access to share your dataset with the community. To do so, you will need to use the [`s3cmd`](https://doc.s3.valeria.science/fr/stockage/s3/clients/s3cmd.html) client instead. You can access it through a terminal via the [JupyterHub server](https://jupyter.valeria.science/hub/spawn) on VALERIA.

* Once on JupyterHub, open a terminal and enter the following command:

```
s3cmd signurl s3://norlab/fr2021_dataset/winter_dataset.zip/winter.zip $(echo "`date +%s` + 3600 * 24 * 1000" | bc)
```

This command returns a URL to download the dataset, which is valid for 1000 weeks. It is up to you to define the expiry date for your URL, but beware that an expired URL will prevent other people in the scientific community from accessing your dataset.

* You can then create a page to share the link that allows you to access your dataset. We suggest your to use this Wiki to share your dataset. Here is the example for the [Kilometer-scale autonomous navigation in subarctic forests: challenges and lessons learned dataset](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Kilometer-scale-autonomous-navigation-in-subarctic-forests:-challenges-and-lessons-learned).
