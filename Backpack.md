# Add any interesting information about the Backpack that could help others students!
---

# SSH information
**Wifi name:** backpack
### Xavier
```
Username xavier: robot
Hostname xavier: backpack-xavier
IP address xavier: 10.42.0.1
```

# Switch Configuration (Ubiquiti Lite 8 PoE)
```
Unifi switch  name: Backpack Switch
Unifi account user: norlab
Static IP address: 192.168.3.20
```
The static IP was set following [this site](https://community.ui.com/questions/How-to-set-a-specific-IP-for-a-new-switch/70253208-a293-4077-beba-65a110f69a0b).

## To connect to the switch, you need to:
> 1. Use a Windows computer and install the following [Unifi Network application](https://www.ui.com/download/unifi/).
> 1. Change your IP address to be on the same subnet as the switch (look at the beginning of the section).
> 1. Start the Unifi Network application and click on "Launch a Browser to Manage the Network".
> 1. You should see the switch under "Unifi Devices". It can be managed from there. 

## VLANs and ports
The switch has 2 VLANs configured to optimize the network flow between each camera and its network card on the Xavier. It was configured following [this guide](https://community.ui.com/questions/Vlans-through-UniFi-Switch-Lite-8-POE/024c1205-2dd9-4dc0-b056-becaa3e4f173).
  - VLAN 1 : eth1 (Port 8), Camera 1 (Port 1) and Lidar (Port 5) 
  - VLAN 2 : eth0 (Port 7) and Camera 2 (Port 2)

The port 6 is reserved for local access to the switch and network.
