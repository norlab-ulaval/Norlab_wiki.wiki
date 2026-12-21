This guide's purpose is to give a quick overview of how the Mamba Server is set up and how to administer it. For using Mamba, see the [User guide](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Mamba-Server-User-Guide). The lab NAS can also be mounted on Mamba, see the [NAS guide](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Mamba-Connection-to-NAS).

Mamba has 2 x NVIDIA RTX PRO 6000 Max-Q and 2 x NVIDIA RTX A6000, each capped at 250 W.
It runs Debian 13 with Debian's own packages. This includes Slurm 24.11, Munge, and MariaDB. The NVIDIA driver (620) comes from NVIDIA's repository, since Debian's driver (550) does not support the RTX PRO 6000. Apptainer comes from its GitHub releases, since it is not in Debian.
There are **no automatic updates**. Upgrade manually, and plan a reboot after a kernel or driver upgrade.

# Installation

1. Install Debian 13 from the USB installer (graphical install).
   - Set the hostname to `mamba`, a root password, and your user account.
   - Partition with LVM. Mamba has two 2 TB NVMe SSDs.
     - The first NVMe (`nvme0n1`) holds the system and the homes, without swap.
     - On the second NVMe (`nvme1n1`), create a volume group `data-vg` with two logical volumes. First `swap` (16 GiB, entered as 17.2 GB since the installer counts in decimal GB), used as swap area. Then `data` with the rest, formatted ext4 and mounted on `/data`.
     - The swap lets four 64 GB jobs fit at once, since Slurm counts it as memory.
   - For software, select only "SSH server" and "standard system utilities" (no desktop).
   - Enable the `contrib`, `non-free`, and `non-free-firmware` components.
   - Plug the network cable into the `enp68s0` port.

2. Log in as root, install `sudo`, and make your account an admin. Log out and back in as yourself afterwards.
   ```
   su -
   apt install sudo
   adduser <username> sudo
   ```

3. Add `nofail` to the `/data` and swap lines of `/etc/fstab`, so that Mamba still boots if the data disk fails.
   ```
   /dev/mapper/data--vg-data /data ext4 defaults,nofail 0 2
   /dev/mapper/data--vg-swap none swap sw,nofail 0 0
   ```
   Set swappiness to 10, so that the swap is only used when memory really runs out.
   ```
   echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
   sudo sysctl --system
   ```

4. Pick the fastest Debian mirror, otherwise downloads are slow.
   ```
   sudo apt install netselect-apt
   sudo netselect-apt trixie
   ```
   `netselect-apt` writes a `sources.list` in the current folder. Copy its mirror into `/etc/apt/sources.list`, keeping `contrib non-free non-free-firmware`.

5. Upgrade everything and install the usual tools.
   ```
   sudo apt update
   sudo apt full-upgrade
   sudo apt install linux-headers-amd64 amd64-microcode htop nvtop tmux git rsync
   ```
   Add NVIDIA's repository, then install the driver with the open kernel modules (required by the RTX PRO 6000). The pinning package keeps the driver on the 620 branch during upgrades.
   ```
   wget https://developer.download.nvidia.com/compute/cuda/repos/debian13/x86_64/cuda-keyring_1.1-1_all.deb
   sudo dpkg -i cuda-keyring_1.1-1_all.deb
   rm cuda-keyring_1.1-1_all.deb
   sudo apt update
   sudo apt install nvidia-driver-pinning-620
   sudo apt install nvidia-open
   sudo systemctl enable nvidia-persistenced
   sudo reboot
   ```

6. Cap each GPU at 250 W at every boot. The four GPUs can draw 300 W each, which is too much for the 1600 W power supply.
   ```
   sudo nano /etc/systemd/system/gpu-power-limit.service
   ```
   ```
   [Unit]
   Description=Cap every NVIDIA GPU at 250 W
   After=nvidia-persistenced.service
   Before=slurmd.service

   [Service]
   Type=oneshot
   ExecStart=/usr/bin/nvidia-smi -pl 250
   RemainAfterExit=yes

   [Install]
   WantedBy=multi-user.target
   ```
   ```
   sudo systemctl daemon-reload
   sudo systemctl enable --now gpu-power-limit.service
   ```
   Check that every GPU shows `250.00 W`.
   ```
   nvidia-smi --query-gpu=index,name,power.limit --format=csv
   ```

7. Install Slurm, its database, and Apptainer.
   ```
   sudo apt install munge slurmctld slurmd slurm-client slurmdbd mariadb-server
   ```
   Debian creates the `slurm` and `munge` users, the munge key, and the Slurm folders.
   Download the `.deb` of the [latest Apptainer release](https://github.com/apptainer/apptainer/releases). It needs `libfuse3-3`, which Debian 13 no longer ships, so also download [libfuse3-3 from Debian 12](https://packages.debian.org/bookworm/amd64/libfuse3-3/download). Install both together.
   ```
   sudo apt install ./libfuse3-3_3.14.0-4_amd64.deb ./apptainer_1.4.5_amd64.deb
   ```

8. Configure MariaDB with the settings recommended by Slurm.
   ```
   sudo nano /etc/mysql/mariadb.conf.d/99-slurm.cnf
   ```
   ```
   [mysqld]
   innodb_buffer_pool_size=4096M
   innodb_log_file_size=64M
   innodb_lock_wait_timeout=900
   max_allowed_packet=16M
   ```
   Then create the database. Its user logs in through the system user `slurm`, so no password is needed.
   ```
   sudo systemctl restart mariadb
   sudo mariadb
   > CREATE DATABASE slurm_acct_db;
   > CREATE USER 'slurm'@'localhost' IDENTIFIED VIA unix_socket;
   > GRANT ALL ON slurm_acct_db.* TO 'slurm'@'localhost';
   > quit;
   ```

9. Configure the Slurm database daemon.
   ```
   sudo nano /etc/slurm/slurmdbd.conf
   ```
   ```
   AuthType=auth/munge
   DbdHost=localhost
   SlurmUser=slurm
   LogFile=/var/log/slurm/slurmdbd.log
   PidFile=/run/slurmdbd/slurmdbd.pid
   StorageType=accounting_storage/mysql
   StorageHost=localhost
   StorageUser=slurm
   StorageLoc=slurm_acct_db
   PurgeEventAfter=1month
   PurgeJobAfter=12month
   PurgeResvAfter=1month
   PurgeStepAfter=1month
   PurgeSuspendAfter=1month
   PurgeTXNAfter=12month
   PurgeUsageAfter=24month
   ```
   ```
   sudo chown slurm:slurm /etc/slurm/slurmdbd.conf
   sudo chmod 600 /etc/slurm/slurmdbd.conf
   sudo systemctl enable --now slurmdbd
   ```

10. Configure Slurm. `RealMemory` counts the RAM plus the swap, so it is above the physical RAM (`config_overrides` allows it). For fair share, one A6000 hour counts as 16 CPU hours, and one RTX PRO 6000 hour as 32, since it is about twice as fast.
    ```
    sudo nano /etc/slurm/slurm.conf
    ```
    ```
    ClusterName=mamba
    SlurmctldHost=mamba
    SlurmUser=slurm
    StateSaveLocation=/var/lib/slurm/slurmctld
    SlurmdSpoolDir=/var/lib/slurm/slurmd
    SlurmctldPidFile=/run/slurmctld/slurmctld.pid
    SlurmdPidFile=/run/slurm/slurmd.pid
    SlurmctldLogFile=/var/log/slurm/slurmctld.log
    SlurmdLogFile=/var/log/slurm/slurmd.log
    ProctrackType=proctrack/cgroup
    TaskPlugin=task/cgroup,task/affinity
    SelectType=select/cons_tres
    SelectTypeParameters=CR_Core_Memory
    GresTypes=gpu
    DefMemPerCPU=4000
    ReturnToService=2
    EnforcePartLimits=ALL
    SlurmdParameters=config_overrides
    AccountingStorageType=accounting_storage/slurmdbd
    AccountingStorageHost=localhost
    AccountingStorageEnforce=associations
    AccountingStorageTRES=gres/gpu,gres/gpu:a6000,gres/gpu:pro_6000
    JobAcctGatherType=jobacct_gather/cgroup
    PriorityType=priority/multifactor
    PriorityWeightFairshare=10000
    PriorityWeightAge=1000
    NodeName=mamba CPUs=64 Boards=1 SocketsPerBoard=1 CoresPerSocket=32 ThreadsPerCore=2 RealMemory=265000 Gres=gpu:a6000:2,gpu:pro_6000:2
    PartitionName=gpu Nodes=mamba Default=YES DefaultTime=1-00:00:00 MaxTime=1-00:00:00 TRESBillingWeights="CPU=1.0,GRES/gpu:a6000=16,GRES/gpu:pro_6000=32" State=UP
    ```
    Let Slurm detect the GPUs each time it starts. The `/dev/nvidiaN` numbers of the cards can change at a reboot, so they are not listed by hand.
    ```
    echo 'AutoDetect=nvidia' | sudo tee /etc/slurm/gres.conf
    ```
    Slurm names each GPU type after the card's model, in lowercase with underscores instead of spaces (`nvidia_rtx_a6000` and `nvidia_rtx_pro_6000_blackwell_max-q_workstation_edition`). A type in `slurm.conf` matches every card whose name contains it, so we use `a6000` and `pro_6000`.
    Isolate each job to its CPUs, GPUs, and memory. A job uses at most 96% of its `--mem` in RAM and 4% in swap.
    ```
    sudo nano /etc/slurm/cgroup.conf
    ```
    ```
    ConstrainCores=yes
    ConstrainDevices=yes
    ConstrainRAMSpace=yes
    ConstrainSwapSpace=yes
    AllowedRAMSpace=96
    AllowedSwapSpace=4
    ```
    Start Slurm, then create the cluster and the lab account.
    ```
    sudo systemctl enable slurmctld slurmd
    sudo systemctl restart slurmctld slurmd
    sudo sacctmgr add cluster mamba
    sudo sacctmgr add account norlab
    ```

11. Keep a logout from deleting the shared memory of running jobs. Without it, PyTorch jobs crash when their owner logs out.
    ```
    sudo mkdir -p /etc/systemd/logind.conf.d
    sudo nano /etc/systemd/logind.conf.d/50-slurm.conf
    ```
    ```
    [Login]
    RemoveIPC=no
    ```
    ```
    sudo systemctl restart systemd-logind
    ```

12. Block the GPUs in all logins, so that they are only used through Slurm.
    ```
    sudo mkdir -p /etc/systemd/system/user.slice.d
    sudo nano /etc/systemd/system/user.slice.d/50-no-gpu.conf
    ```
    ```
    [Slice]
    DevicePolicy=closed
    DeviceAllow=char-pts rw
    DeviceAllow=/dev/ptmx rw
    DeviceAllow=/dev/tty rw
    DeviceAllow=/dev/fuse rw
    DeviceAllow=/dev/loop-control rw
    DeviceAllow=block-loop rw
    ```

13. Limit logins to 2 CPU threads and 4 GB of RAM per user. A login process that goes over 4 GB is killed instead of using the swap, which is kept for jobs.
    ```
    sudo mkdir -p /etc/systemd/system/user-.slice.d
    sudo nano /etc/systemd/system/user-.slice.d/50-limits.conf
    ```
    ```
    [Slice]
    CPUQuota=200%
    MemoryMax=4G
    MemorySwapMax=0
    ```
    ```
    sudo systemctl daemon-reload
    ```

14. Delete `/tmp` files older than 1 day, since `/tmp` is in RAM and no job lasts longer.
    ```
    sudo nano /etc/tmpfiles.d/tmp.conf
    ```
    ```
    Q /tmp 1777 root root 1d
    x /tmp/tmux-*
    ```

15. Set the `squeue` layout, the `sq` shortcut, and the Apptainer build folder for everyone. Without `APPTAINER_TMPDIR`, builds unpack in `/tmp` (RAM) and hit the login memory limit.
    ```
    sudo nano /etc/profile.d/slurm.sh
    ```
    ```
    export SQUEUE_FORMAT2="JobArrayID:13,UserName:10,Name:21,State:10,TimeUsed:12,TimeLeft:12,Reason:14,tres-alloc:60"
    squeue() {
        command squeue "$@" | sed -E 's/billing=[0-9]+,?//; s/,?node=1//; s|gres/gpu=[0-9]+,?||; s|gres/gpu:|gpu:|g; s/ None( +)/ -   \1/; s/(PENDING +)0:00( +)/\1-   \2/; s/TRES_ALLOC/RESOURCES/; s/,? *$//'
    }
    alias sq='squeue -u $USER'
    export APPTAINER_TMPDIR=/var/tmp
    ```

16. Allow cron only for root and the admins, since cron jobs bypass the login limits.
    ```
    printf 'root\n<username>\n' | sudo tee /etc/cron.allow
    ```

17. Install the script that adds a new user. Only root can run it.
    ```
    nano ~/add_mamba_user.sh
    ```
    ```bash
    #!/bin/bash
    # Add a lab member on Mamba: Linux login with a temporary password that must be
    # changed at first login, Slurm registration under norlab, and a folder /data/<user>.
    # Usage: sudo add_mamba_user <username>
    set -euo pipefail
    user=$1
    read -rsp "Temporary password for $user: " password
    echo
    adduser --disabled-password --comment "" "$user"
    echo "$user:$password" | chpasswd
    passwd --expire "$user"
    sacctmgr -i add user "$user" Account=norlab
    install -d -o "$user" -g "$user" -m 755 "/data/$user"
    echo "Done: $user can log in with the temporary password and must change it."
    ```
    ```
    sudo install -m 700 -o root -g root ~/add_mamba_user.sh /usr/local/sbin/add_mamba_user
    rm ~/add_mamba_user.sh
    ```

18. Reboot and check that the node is `idle`.
    ```
    sudo reboot
    sinfo -o "%n %G %t"
    ```
    It should show `mamba gpu:a6000:2(S:0),gpu:pro_6000:2(S:0) idle`. `sudo slurmd -G` lists each card with its detected type and `/dev/nvidiaN`.

# Add a new user

```bash
sudo add_mamba_user <username>
```
It asks for the temporary password. Then it creates the Linux account with the password expired, registers the user in Slurm under `norlab`, and creates `/data/<username>`.

To give someone admin rights, run `sudo adduser <username> sudo`. Remove them with `sudo deluser <username> sudo`. Admins can read all files, change Slurm, and reboot Mamba.

# Admin tasks

To use the GPUs, or more than 2 CPU threads and 4 GB, outside Slurm (for debugging), open a shell outside the login limits. Type `exit` to leave it.
```bash
sudo systemd-run --uid=$USER --shell
```
Add a shortcut for it, `gpushell`, to your `~/.bashrc`.
```bash
alias gpushell='sudo systemd-run --uid=$USER --shell'
```

Check that everything is running.
```bash
sinfo                                   # node state, should be idle or mixed
systemctl status slurmctld slurmd slurmdbd
sshare -a                               # fair-share usage per user
sacct -a -S <date> -X                   # all jobs since <date>
```

After changing a systemd file, run `sudo systemctl daemon-reload`. After changing a Slurm file, run `sudo systemctl restart slurmctld slurmd`.

Run `apt upgrade` from `gpushell`. A kernel upgrade rebuilds the NVIDIA module, which needs more than the 4 GB of a login and fails there.

## Maintenance and reboots

Before a reboot or any maintenance, drain the node. Running jobs keep going, and new jobs wait in the queue.
```bash
sudo scontrol update nodename=mamba state=drain reason="maintenance"
```
`sinfo` shows `drng` while jobs are still running, and `drain` once they are done. Then reboot or do the maintenance. Every login session is killed by a reboot.

The node stays drained after a reboot. Put it back in service when you are done.
```bash
sudo scontrol update nodename=mamba state=resume
```
The same command brings the node back if a problem left it `drain` or `down`.

Avoid `state=down`, which kills the running jobs.