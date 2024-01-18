* [Backpack](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Backpack)
* [Husky](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Husky)
* [Marmotte 1](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Marmotte-1)
* [Marmotte 2](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Marmotte-2)
* [Warthog](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Warthog)
* [UR10E Robotic Arm](https://github.com/norlab-ulaval/Norlab_wiki/wiki/UR10E-Robotic-Arm)

## ssh config

Put this code into your `.ssh/config` file (or download the file directly with `wget -O ~/.ssh/config https://raw.githubusercontent.com/norlab-ulaval/Norlab_wiki/main/robots/config`) to get easy access to Norlab's robots without the hassle of remembering IP addresses.

```
# GitHub

Host github.com
   HostName ssh.github.com
   Port 443

# NORLAB robots

Host marmotte-dell
    Hostname 192.168.5.100
    User robot

Host marmotte-xavier
    Hostname 192.168.5.101
    User robot

Host husky
    Hostname 192.168.0.2
    User husky

Host backpack
    Hostname 10.42.0.1
    User robot

Host warthog-high-level
    Hostname 192.168.0.3
    User robot

Host warthog-low-level
    Hostname 192.168.0.2
    User administrator

Host warthog-jetson-orin
    Hostname 192.168.0.5
    User robot

Host sphere
    Hostname 192.168.13.1
    User ubuntu

Host sphere-wifi
    Hostname 192.169.13.1
    User ubuntu

Host cube
    Hostname 10.42.0.1
    User ubuntu
```

Then simply ssh e.g. `ssh husky`. Also, you can use `ssh-copy-id husky` to free yourself of writing passwords each time.
