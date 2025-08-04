This guide explains how to set up RTK with the emlid gnss.

# Connectivity

In the warthog pelican case:
- Turn on the braker for the usb hub.
- Make sure the USB is plugged in the `high-level` computer.
- Verify that the emlid M2 module LoRa radio module is plugged it.
- Verify that the LoRa antennas are plugged in the LoRa radio.


![IMG_8992](https://github.com/user-attachments/assets/952c83c9-37f1-4a75-8022-87d023f04d33)

# Set up the Receivers

- Connect to the warthog wifi
- Access to the reicevers' emlid interface: on `Sturdy Steve` there is a bookmark called emlid click on `open all tabs`.
- For the `front`, `right` and `left` receivers in the Emlid interface go to `Correction Input` then select LoRa radio with the following settings:

<img width="1520" height="717" alt="image (8)" src="https://github.com/user-attachments/assets/fcd9eb8b-a9d5-484f-827a-8e37abc7f00f" />

# Set up the Base Station

- Turn on the RS3 Base Station

![IMG_8997](https://github.com/user-attachments/assets/d24d1af1-3ec4-47bb-b32f-3af5ae4d83a0)

- Connect to the `Reach RS3` Wifi and access the Emlid interface
- Go to `Correction Output` and select LoRa radio, make sure that the frequency is the same as the receivers.
- Go to `Base Settings` and select `Manual`, set the antenna height and type measured height = 0.15. This correspond to the alumnium extension (0.15m). The interface will add 0.134 (distance between the bottom of the antenna and the phase offset center).  
<img width="597" height="235" alt="image" src="https://github.com/user-attachments/assets/877a70bf-a227-4148-9d65-67d96d3ccd61" />
