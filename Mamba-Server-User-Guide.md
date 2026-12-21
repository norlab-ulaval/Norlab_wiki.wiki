This guide's purpose is to give a quick overview of how to use the Mamba Server.

Mamba is the lab's GPU server. It has 2 x NVIDIA RTX PRO 6000 Max-Q (96 GB), 2 x NVIDIA RTX A6000 (48 GB), 64 CPU threads, and 256 GB of RAM, and runs Debian 13.
Everything that needs a GPU or a lot of CPU runs as a Slurm job.

The admins are David-Alexandre Duclos and Gabriel Jeanson. For how Mamba is set up, see [this guide](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Mamba-Server-Setup-Guide).

# Connecting

1. Ask an admin for an account. You get a temporary password that you must change at your first login.
2. Connect from the university network or the VPN.
   ```
   ssh <username>@132.203.26.231
   ```
3. Add your SSH key so you don't need the password every time.
   ```
   ssh-copy-id <username>@132.203.26.231
   ```

# Where to put things

Mamba has two 2 TB NVMe SSDs. The first holds the system and the homes, and the second holds `/data`.
- `/home/<username>` (your home) is for code and can also hold outputs.
- `/data/<username>` is for datasets and outputs.
- The lab NAS can also be mounted on Mamba, see the [NAS guide](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Mamba-Connection-to-NAS).

Only you can write in your home and `/data` folders.

# What you can do outside Slurm

Logins are limited to **2 CPU threads and 4 GB of RAM** per user, and **cannot use the GPUs**.
This is enough for `git`, editing, `rsync`, `scp`, `unzip`, and `tar`. Anything heavier goes in a job.

`nvidia-smi` in a login prints `Failed to initialize NVML: Unknown Error`. This is normal. The GPUs are only visible inside a job.

# Containers

Users do not have root access, so every project runs in an [Apptainer](https://apptainer.org/docs/user/latest/) container. Docker and Podman are not installed.

Build the image on your own computer and copy it to Mamba, or build it in a job. It can come from a definition file or from an existing Docker image.
```bash
apptainer build myproject.sif Apptainer.def
# or
apptainer build myproject.sif docker://pytorch/pytorch:2.7.1-cuda12.8-cudnn9-runtime
```

The RTX PRO 6000 needs **CUDA 12.8 or newer**. PyTorch builds for CUDA 12.8 or newer (`cu128`, `cu129`, `cu130`) work on all four GPUs. Older builds (`cu124`, `cu126`) only work on the A6000.

Run your code in the container with `--nv` to see the GPUs, and with `--bind` to mount your data.
```bash
apptainer exec --nv --bind /data/$USER:/data myproject.sif python3 train.py --config config/myconfig.yaml
```

# Running jobs

Write a Slurm job script, for example `job.sh`.
```bash
#!/bin/bash
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=16
#SBATCH --mem=64G
#SBATCH --time=1-00:00:00
#SBATCH --job-name=myjob
#SBATCH --output=%x-%j.out

cd ~/myproject || exit
apptainer exec --nv --bind /data/$USER:/data myproject.sif \
  python3 train.py --config config/myconfig.yaml
```

Then queue it and follow it.
```bash
sbatch job.sh      # submit
squeue             # all jobs (sq for only yours)
scancel <jobid>    # cancel a job
sacct -X           # your finished jobs, with their state
```

Things to know:
- **GPUs.** `--gres=gpu:1` gives you any free GPU. To choose the type, use `--gres=gpu:pro_6000:1` or `--gres=gpu:a6000:1`. For multi-GPU training, ask for two GPUs of the same type, for example `--gres=gpu:pro_6000:2`. A job without `--gres` sees no GPU. Slurm sets `CUDA_VISIBLE_DEVICES` for you, so don't change it.
- **CPUs and memory.** Ask for what you need. Without options, you get 1 core (2 threads) and 8 GB. A job that goes over its `--mem` is killed and shows `OUT_OF_MEMORY` in `sacct`.
- **Time.** The maximum is **1 day**, and a job asking for more is rejected. For longer training, save checkpoints and resume in a new job.
- **Fair share.** When the GPUs are busy, the person who used Mamba the least in the last week or two goes first. An RTX PRO 6000 hour counts as twice an A6000 hour. Running jobs are never stopped.

## Interactive jobs

To debug on a GPU with a shell:
```bash
srun --gres=gpu:1 --cpus-per-task=4 --mem=16G --time=2:00:00 --pty bash
```

To watch the GPU usage of one of your running jobs:
```bash
srun --jobid=<jobid> --overlap --pty nvtop
```