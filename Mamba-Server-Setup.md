# Installation

- Install Ubuntu Server 2024
- No LVM group
- Install nvidia drivers
- Config adduser
```bash
# /etc/adduser.conf

# Uncomment the line
DSHELL=/bin/bash

# Change the line
EXTRA_GROUPS="docker"
```

# Add a new user

```bash
sudo useradd -c 'Full name' -m <username> -G docker
sudo passwd <username>
sudo chsh -s /bin/bash <username>
```
