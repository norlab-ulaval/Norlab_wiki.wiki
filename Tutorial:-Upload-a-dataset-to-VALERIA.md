The University provided access to cutting edge data storage and transfer solutions through the [VALERIA](https://valeria.science/a-propos) service. Most notably, professors have access to 6 Tb of [Amazon S3](https://aws.amazon.com/s3/) storage through VALERIA. This storage is ideal for managing datasets. In this tutorial, we will cover how to get access to this storage, upload data and eventually share datasets with the community.

*This guide was written by Dominic Baril, 2022*

# Getting access to the storage

* You will first need to [create a VALERIA account](https://valeria.science/inscription), and ask for your supervisor to give you access to the platform. 

* Once your account is created, you need to ask for permission to access to the storage. For example, François has a /norlab repository.

* You then need to configure your access to the storage. If you are on Ubuntu, the easiest client to configure is rclone. Follow the [steps shown on this page](https://doc.s3.valeria.science/fr/stockage/s3/clients/rclone.html) to configure it on your local computer. You will need to enter your access keys, which can be found on your [VALERIA dashboard](https://doc.s3.valeria.science/fr/stockage/s3/clients/rclone.html). Once your rclone is configured to have access to VALERIA's S3 storage, you should see the following return when entering the `rclone config` command:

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

* 
