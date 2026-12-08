# mamba — mounting Bigfoot NAS shares

Dec 8, 2026 · @Effie Daum

## Overview

mamba reaches the Bigfoot NAS (Synology) over a private link through a dedicated switch. The shared Deployments folder mounts at boot over NFS; each user's NAS home folder mounts on demand over SMB.

| Item | Value |
| --- | --- |
| mamba, campus interface | `enp68s0`, 132.203.26.231 (DHCP), carries internet |
| mamba, private interface | `enp70s0`, 192.168.2.5/24 (static) |
| NAS, private address | 192.168.2.1 (campus: 132.203.26.197) |
| Deployments | NFSv4.1 `/volume2/Deployments` → `/mnt/bigfoot/Deployments`, at boot, readable by all users |
| User home | SMB `//192.168.2.1/home` → `/home/<mamba_user>/nas`, mounted by the user with their DSM password |

## Network setup on mamba

mamba's network is managed by ifupdown and dhcpcd through `/etc/network/interfaces`. Do not install NetworkManager (the `network-manager` package, which provides `nmcli`): it overwrites `/etc/resolv.conf` with an empty file and breaks DNS.

The private interface has a static address and no gateway, so internet traffic stays on `enp68s0`. Add to `/etc/network/interfaces`:

```
auto enp70s0
iface enp70s0 inet static
    address 192.168.2.5/24
```

Then bring it up and check it:

```bash
sudo ifup enp70s0
ping -c2 192.168.2.1
ip route get 192.168.2.1     # should show dev enp70s0
```

## Deployments share (NFSv4.1, mounted at boot)

All mamba users read Deployments as one NAS account, because the NFS rule maps every client user to it.

**On the NAS (DSM):**

1. Control Panel → File Services → NFS: enable NFS; Maximum NFS protocol = NFSv4.1.
2. Control Panel → Shared Folder → Deployments → Edit → NFS Permissions: a rule for `192.168.2.5`, Read/Write, Squash = Map all users to admin (or guest for read-only).
3. Same folder → Permissions: give that admin or guest account access, and make sure the account is enabled in User & Group (DSM 7 disables both by default).

**On mamba:**

```bash
sudo apt install nfs-common
showmount -e 192.168.2.1     # must list /volume2/Deployments for 192.168.2.5
sudo mkdir -p /mnt/bigfoot/Deployments
```

Line in `/etc/fstab`:

```
192.168.2.1:/volume2/Deployments  /mnt/bigfoot/Deployments  nfs  vers=4.1,_netdev,nofail  0  0
```

```bash
sudo systemctl daemon-reload
sudo mount /mnt/bigfoot/Deployments
ls /mnt/bigfoot/Deployments   # as a normal user
```

`nofail` lets mamba boot when the NAS is down. The folder lists as `d---------` because Synology uses ACLs that NFS cannot show; access still works.

## User home folder (SMB, mounted by the user)

Each user mounts their own NAS home with their DSM password; no password is stored on mamba. It mounts in a subfolder, `~/nas`, so the local home and SSH keys still work when the NAS is down.

**On the NAS (DSM):**

1. Control Panel → User & Group → Advanced: Enable user home service.
2. Control Panel → File Services: enable SMB.
3. User & Group → the user → Edit: account enabled, Applications → SMB allowed, Permissions → homes Read/Write.

**On mamba (admin, once per user):**

```bash
sudo apt install cifs-utils
sudo mkdir -p /home/<mamba_user>/nas && sudo chown <mamba_user>:<mamba_user> /home/<mamba_user>/nas
```

Line in `/etc/fstab` (`user,noauto`: not mounted at boot, the user may mount it, no password in the file):

```
//192.168.2.1/home  /home/<mamba_user>/nas  cifs  user,noauto,username=<nas_user>,uid=<mamba_user>,gid=<mamba_user>,file_mode=0600,dir_mode=0700  0  0
```

```bash
sudo systemctl daemon-reload
```

**What the user runs:**

```bash
mount ~/nas      # asks for the DSM password
umount ~/nas     # when done
```

On Synology, `home` is the logged-in user's own folder. pam\_mount (automatic mount at login) does not work for SSH-key logins, since no password is typed.

## Troubleshooting

Do not install `nmcli` it will mess up with the ethernet (internet) connection of device `enp68s0` !!

| Symptom | Cause | Fix |
| --- | --- | --- |
| NFS mount fails | Wrong export path or `daemon-reload` not run | `showmount -e 192.168.2.1` gives the path; run `sudo systemctl daemon-reload` after editing fstab |
| `mount ~/nas`: error(13) | DSM login or share refused | Use the DSM password; check account enabled, SMB allowed, home service on, mamba not in the Allow/Block List; `sudo dmesg \| grep -i cifs` |

Open issue: the private link negotiated 100 Mb/s. Check `cat /sys/class/net/enp70s0/speed`; a Cat5e/Cat6 cable or a gigabit switch should give 1000.
