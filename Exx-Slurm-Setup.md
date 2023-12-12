# Exx setup

This guide's purpose is to give a quick overview on how to install Slurm and Docker on compute servers.

## Slurm

To manage jobs on the Exx server, we use [Slurm Workload Manager](https://slurm.schedmd.com/overview.html). I allows to schedule jobs and manage resources like GPU.

Here's a [short introduction to Slurm by Bull](https://slurm.schedmd.com/slurm_ug_2011/Basic_Configuration_Usage.pdf).

### Installation

To install Slurm, we follow the [instructions from slothparadise](https://www.slothparadise.com/how-to-install-slurm-on-centos-7-cluster/). Note that you may need this line to a free number:

```bash
MUNGEUSER=991
```

Use [Slurm Configuration Tool](https://slurm.schedmd.com/configurator.easy.html) to generate configuration files. Here's the parameters we used:

![Config used](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Exx_Slurm_Setup/images/configurator.png)

Put the generated configurations into /etc/slurm.

Generate a cgroup configuration file from the example:

```bash
cp cgroup.conf.example cgroup.conf
```

Configurations for Exx are stored here: [willGuimont/exx_slurm_config](https://github.com/willGuimont/exx_slurm_config)

### Accounting

[https://gist.github.com/DaisukeMiyamoto/d1dac9483ff0971d5d9f34000311d312](https://gist.github.com/DaisukeMiyamoto/d1dac9483ff0971d5d9f34000311d312)
[https://slurm.schedmd.com/accounting.html#mysql-configuration](https://slurm.schedmd.com/accounting.html#mysql-configuration)

[https://slurm.schedmd.com/accounting.html#mysql-configuration](https://slurm.schedmd.com/accounting.html#mysql-configuration)
[https://slurm.schedmd.com/accounting.html#database-configuration](https://slurm.schedmd.com/accounting.html#database-configuration)

```bash
sacctmgr add user brian Account=norlab
```

[http://www.ceci-hpc.be/slurm_prio.html#:~:text=Slurm%20computes%20job%20priorities%20regularly,of%20that%20users'%20pending%20jobs.](http://www.ceci-hpc.be/slurm_prio.html#:~:text=Slurm%20computes%20job%20priorities%20regularly,of%20that%20users'%20pending%20jobs.)

### GRES

[https://www.mail-archive.com/slurm-users@lists.schedmd.com/msg04744.html](https://www.mail-archive.com/slurm-users@lists.schedmd.com/msg04744.html)

Ldd nvml

## Docker

Install Docker Engine and follow the post-installation steps for Linux to allow non-sudo users to use docker.

Start docker on boot:

```bash
sudo systemctl enable docker.service
sudo systemctl enable containerd.service
```

## Install nvidia-container-toolkit

```bash
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
   && curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.repo | sudo tee /etc/yum.repos.d/nvidia-docker.repo
 
sudo yum clean expire-cache
sudo yum install nvidia-container-toolkit -y
```

Verify that you can see GPUs from docker containers:

```bash
docker run --rm --gpus all -e NVIDIA_VISIBLE_DEVICES=all nvidia/cuda:11.0-base nvidia-smi
```

## Cron job to clean docker compose files

Add those lines to the cronjob file with `crontab -e`:

```
0 9 * * 3 docker network prune
30 9 * * 3 docker container prune
```

## Add a new user

```bash
useradd -c 'Full name' -m <username> -G docker
```

Add the following line to the new user's `.bashrc`:

```bash
PATH=$PATH:/usr/local/bin
```

Add the user to account manager:

```bash
sacctmgr add user <username> Account=norlab
```

Add an example job `example_job.sh`:

```bash
#!/bin/bash
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=8
#SBATCH --time=4-00:00
#SBATCH --job-name=ExampleJob
#SBATCH --output=%x-%j.out

docker run --rm bash -c "echo 'working from slurm'"
```
