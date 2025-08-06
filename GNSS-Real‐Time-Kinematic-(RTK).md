This guide explains how to set up RTK with the emlid gnss.

# Connectivity

In the warthog pelican case:
- Turn on the braker for the usb hub.
- Make sure the USB cable is plugged in the USB hub and in the `high-level` computer.
   <img src="https://github.com/user-attachments/assets/b58d0912-60ac-4963-878d-87be6225483c" alt="USB Connection" width="600" />

- Verify that the emlid M2 module LoRa radio module is plugged it.
- Verify that the LoRa antennas are plugged in the LoRa radio.
<img src="https://github.com/user-attachments/assets/4280b2ed-42cc-43f5-8f48-6eb6b1e1352c" alt="LoRa Setup" width="600" />


# Set up the Receivers

- Connect to the warthog wifi
- Access to the reicevers' emlid interface: on `Sturdy Steve` there is a bookmark called emlid click on `open all tabs`.
``` shell
http://192.168.3.205/ #front
http://192.168.3.204/ #right
http://192.168.3.203/ #left
```
- For the `front`, `right` and `left` receivers in the Emlid interface go to `Correction Input` then select LoRa radio with the following settings:
<img src="https://github.com/user-attachments/assets/5c667964-2104-43c8-ba37-b8c029c630bc" alt="Correction Input Settings" width="600" />


# Set up the Base Station

- Plug in the Radio antenna and put the aluminum extension at the bottom of the RS3
 
<img src="https://github.com/user-attachments/assets/a1d4087e-b8bf-4445-9b18-a5b0385636b4" alt="Base Settings" width="600" />

- Power on the RS3 Base Station
- Connect to the `Reach RS3` Wifi and access the Emlid interface:
``` shell
http://192.168.42.1/ #RS3
```
- Go to `Correction Output` and select LoRa radio, make sure that the frequency is the same as the receivers.
- Go to `Base Settings` and select `Manual`, set the antenna height and type measured height = 0.15. This correspond to the alumnium extension (0.15m). 

<img src="https://github.com/user-attachments/assets/a1d4087e-b8bf-4445-9b18-a5b0385636b4" alt="Base Settings" width="600" />


The interface will add 0.134 (distance between the bottom of the antenna and the phase offset center) so the antenna height will be set to 0.284m.

<img src="https://github.com/user-attachments/assets/877a70bf-a227-4148-9d65-67d96d3ccd61" alt="Offset Details" width="600" />

- Set the base station coordinates to the one of the Pillar C you will put it on using [those coordinates]:
```
Long: -71.27459561 E
Lat: 46.77944318 N
Ellipsoidal height: 61.803 m
```

<img src="https://github.com/user-attachments/assets/14d05d32-f226-42a7-af35-6376808b102a" alt="Base Coordinates" width="600" />

- Power off the Reach Rs3 and the breaker for the USB hub (receivers) inside the Pelican Case. 

# RTK Connection

- Go outside with Warthog
- Put the RS3 with the extension on the Pillar C and Power it on.
PS: You can find a drawing of where is the pillar [here](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/gnss/Pilier_C.pdf). 
- Power on the USB breaker in the Pelican Case to start the receivers recordings.
- Connect to one of the emlid receivers and verify that the solution is set to `FIX` and not `NONE`. This means that the LoRa connection is working and the base station is sending corrections to the receivers.
- Verify that the topics of /emlid are presents:
```
ros2 topic list | grep /emlid
```
You should see `/front`, `/left` and `/right` topics each including `/fix`, `heading`, `nmea_sentence` topics.
The `fix` is a [NavSatFix](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/NavSatFix.html) message type containing the Latitude, Longitude and height coordinates of the receiver.
The `nmea_sentence` is [Sentence](https://docs.ros.org/en/noetic/api/nmea_msgs/html/msg/Sentence.html) message type containing the sentence according to the NMEA standard (mainly of type GGA) more info [here](https://w3.cs.jmu.edu/bernstdh/web/common/help/nmea-sentences.php).
- Now can you start with you experiment ✨