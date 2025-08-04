This guide explains how to set up RTK with the emlid gnss.

# Connectivity

In the warthog pelican case:
- Turn on the braker for the usb hub.
- Make sure the USB cable is plugged in the USB hub and in the `high-level` computer.
![IMG_9027](https://github.com/user-attachments/assets/b58d0912-60ac-4963-878d-87be6225483c)

- Verify that the emlid M2 module LoRa radio module is plugged it.
- Verify that the LoRa antennas are plugged in the LoRa radio.

![IMG_9021](https://github.com/user-attachments/assets/4280b2ed-42cc-43f5-8f48-6eb6b1e1352c)


# Set up the Receivers

- Connect to the warthog wifi
- Access to the reicevers' emlid interface: on `Sturdy Steve` there is a bookmark called emlid click on `open all tabs`.
``` shell
http://192.168.3.205/ #front
http://192.168.3.204/ #right
http://192.168.3.203/ #left
```
- For the `front`, `right` and `left` receivers in the Emlid interface go to `Correction Input` then select LoRa radio with the following settings:

<img width="1216" height="929" alt="Screenshot from 2025-08-04 11-03-38" src="https://github.com/user-attachments/assets/5c667964-2104-43c8-ba37-b8c029c630bc" />


# Set up the Base Station

![IMG_8997](https://github.com/user-attachments/assets/d24d1af1-3ec4-47bb-b32f-3af5ae4d83a0)

- Turn on the RS3 Base Station
- Connect to the `Reach RS3` Wifi and access the Emlid interface
- Go to `Correction Output` and select LoRa radio, make sure that the frequency is the same as the receivers.
- Go to `Base Settings` and select `Manual`, set the antenna height and type measured height = 0.15. This correspond to the alumnium extension (0.15m). The interface will add 0.134 (distance between the bottom of the antenna and the phase offset center).  
<img width="597" height="235" alt="image" src="https://github.com/user-attachments/assets/877a70bf-a227-4148-9d65-67d96d3ccd61" />
