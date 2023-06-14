# Add any interesting information about Marmotte 1 that could help others students!
---

# SSH information
**Wifi name:** norlab_hot_5G
### Dell
```
Username dell: robot
Hostname dell: marmotte-dell
IP address dell: 192.168.55.77
```
### Xavier
```
Username xavier: robot
Hostname xavier: marmotte-xavier
IP address xavier: 192.168.55.159
```

# Technical Report
Here is document giving informations about Marmotte's motors, batteries and general specs: [Click here](https://github.com/norlab-ulaval/MarmotteTechnical)

# Platform
This is a platform ordered from superdroidrobots.com. An existing model was modified by the manufacturer to fit the specific needs of our equipment on board.
* HD2 Treaded Tank Robot Platform from ([superdroidrobots.com](https://www.superdroidrobots.com/shop/item.aspx/hd2-treaded-atr-tank-robot-platform/789/))

# Motors
Our robot uses two motors with encoders, and two without. The motors chosen are the IG52-04 24VDC 285 RPM Gear Motors
* Link to motors ([with encoders]( https://www.superdroidrobots.com/shop/item.aspx/ig52-04-24vdc-285-rpm-gear-motor-with-encoder/843/))
* Link to motors ([without encoders](https://www.superdroidrobots.com/shop/item.aspx/ig52-04-24vdc-285-rpm-gear-motor/871/))

# Motor controller
The hardware used to communicate from the computer and send commands directly to the motors is the Roboclaw 2X30A Motor Controller from basic micro
* Link to ([Roboclaw]( https://www.basicmicro.com/RoboClaw-2x30A-Motor-Controller_p_9.html))

# Wifi
There is a _TP-Link AC750 Wifi Travel Router_ Module installed on the robot. The SSID is **TP-Link_3A18**. The password is **17716253**. To access the admin panel of the module, connect to the Wifi and go to http://tplinkwifi.net (wait 10-20s even if there's a "Can't access' error page. The web page is slow to initialize). The username is admin and the password is admin. The Wifi device is configured to AP/Rng Ext/Client in order to create a Wifi Access Point to bridge the ethernet connection to Wifi clients.

# Track repair
Mechanical wear will eventually lead to marmotte's chains breaking. This section is a tutorial on how to disassemble marmotte's sides, clean and lubricate the powertrain. 

1- The first step is to remove the set screws holding the sprocket tensionners.

![Set screws](https://raw.githubusercontent.com/norlab-ulaval/Norlab_wiki/main/robots/marmotte/chain_repair_procedure/chain_repair_1.jpg)