This guide's purpose is to give a quick overview of how to install everything required for the Mamba Server.

# Installation

- Install Ubuntu Server 2024
- No LVM group
- Install nvidia drivers
- Enable persistent mode for the nvidia driver: `sudo nvidia-smi -pm 1`
- Reduce timeout for `systemd-networkd-wait-online`:
```bash
sudo systemctl edit --full systemd-networkd-wait-online.service
# Change the line to
ExecStart=/usr/lib/systemd/systemd-networkd-wait-online --timeout=10
```
- Install the nvidia driver: [nvidia drivers installation](https://ubuntu.com/server/docs/nvidia-drivers-installation)
- `sudo apt install nvidia-utils-535-server`
- Install `nvidia-container-toolkit`: [Installation guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). You might need to run `sudo systemctl restart docker.service`

# Add a new user

```bash
sudo useradd -c 'Full name' -m <username> -G docker -s /bin/bash
sudo passwd <username>
# sudo chsh -s /bin/bash <username>
```
