# Add any interesting information about the Husky that could help others students !

# Motion platform

## Motors

The Husky has [MMP S22-346F-24V GP52-079](https://midwestmotion.com/products/brgp/24v/50-59rpm/200-265inlb/MMP%20S22-346F-24V%20GP52-079.pdf) motors with the following parameters :

![Husky Motor](https://raw.githubusercontent.com/norlab-ulaval/Norlab_wiki/main/robots/husky/husky-motors.png)

## Encoders

The motors are sharing a shaft with [these encoders](https://midwestmotion.com/encoders.html).
These encoders have the reference [US Digital E2-1024-375-IE-D-G-B](https://www.usdigital.com/products/encoders/incremental/kit/e2/?q=E2-1024-375-IE-D-G-B)

## Drivers

The Husky has two [MDL-BDC24](https://www.digikey.ca/en/products/detail/texas-instruments/MDL-BDC24/2184732) motor drivers in a controller / device configuration. Communication between both drivers is done through a CAN bus (120 ohm resistors are plugged on each side), while communication with the main onboard computer is done through a serial port.

# Wifi

There is a _TP-Link AC750 Wifi Travel Router_ Module installed on the robot. The SSID is **TP-Link_F34D**. The password is **00650687**. To access the admin panel of the module, connect to the Wifi and go to http://tplinkwifi.net (wait 10-20s even if there's a "Can't access' error page. The web page is slow to initialize). The username is admin and the password is admin. The Wifi device is configured to AP/Rng Ext/Client in order to create a Wifi Access Point to bridge the ethernet connection to Wifi clients.

# Mechanical Details 

* Baseline: 0.55 m
* Wheel radius: 0.165 m