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

# Add a new user

```bash
sudo useradd -c 'Full name' -m <username> -G docker -s /bin/bash
sudo passwd <username>
# sudo chsh -s /bin/bash <username>
```
