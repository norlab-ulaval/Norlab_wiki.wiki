This guide explains how to profit from the 10Gbit network card that we have on the Bigfoot Synology NAS.

### Configuration
The 10Gbit card is accessible on Bigfoot's side and the corresponding ethernet interface is named LAN 5.
The interface is configured as a DHCP server, so your computer's IP address get's assigned automatically.
DHCP configuration is located in `DHCP Server`->`Network Interface`->`LAN 5`.
If you click on Edit, you will find a list of all connected clients.
![NAS DHCP config](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Home/images/nas_dhcp.png)

The NAS itself has a static IP address that's assigned in `Control Panel`->`Network`->`Network Interfaces`->`LAN 5` and is not listed among the connected clients.
The NAS IP address is: 192.168.1.10. You can also find it in [norlab ssh config](https://github.com/norlab-ulaval/Norlab_wiki/wiki/SSH-Config).

### Connection
To make use of the 10Gbit connection, you will either need a 10Gbit card on your computer, or use the Sonnettech Ethernet-to-USB-C adapter.
![Sonnettech adapter](https://www.sonnettech.com/images/prod-solo10g-tb-adapter-p-500.png)

Then, you can either access the web interface on [this address](https://192.168.1.10:5001/), or use your file browser:

- sftp: norlab@192.168.1.10
- smb (Mac): smb://192.168.1.10


**Note that the write speed is currently limited to about 0.2 GB/s for unknown reasons.**