This page gives details on the code and usage of the three Emlid gps on the warthog.

***

# General information
There are three gps on the warthog, two Emlid reach rs+ and one Emlid reach rs. Each of them has a name coming from the four last digit of their serial code. By default the gps are set to UART which mean they can communicate using the RS 232 cable. Below are the names of each gps and the COM port it is using. 

* E845 ----> COM1 ----> dev/ttyS0

* 6802 ----> COM2 ----> dev/ttyS1

* C959 ----> COM3 ----> dev/ttyS2

Here is a picture of the COM ports position, for more info on the warthog computer go there [nuvo-9000-user-manual](https://neousys-web-bucket.s3.us-west-1.amazonaws.com/manual/nuvo-9000-user-manual_v1-4.pdf)
![](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Home/images/com_port_warthog.png)

**IMPORTANT** you will see that if you plug and unplug the cable, nothing will change in the dev/ directory. It's normal, the COM ports are always linked to the same tty wich is always there, it also means that no udev rules are needed.

Placing the right gps at the right place is also important because the code uses the position relative to each gps to compute the pose later. Below is a plan showing where to put the gps.

![](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Home/images/plan_gps_with_pos.png)

# Charging the gps
It's  important to notice that the rs 232 cable does not charge the gps. Hopefully new cable are coming that possibly would allow that. At the moment you have to charge the gps with usb cable.

# Configuration
- To use the Emlid receivers in **real-time** a tutorial is available [here](https://github.com/norlab-ulaval/Norlab_wiki/wiki/GNSS-Real%E2%80%90Time-Kinematic-%28RTK%29).
- To **post-process** the raw data of the Emlid receivers a tutorial is available [here](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Emlid-Data-Postprocessing-%28PPK%29).

# Time synchronization

To do the synchronization, the gpsd and ntpsec package are used. There is an ntp.conf file in /etc/ntpsec that you should not have to touch. There is also a gpsd file in /etc/default , normally you dont have to change anything unless you want to synch with another gps. By default it communicate with the ttyS0 com port which is the E845 front gps. If you want to change that, go in the gpsd file and replace ttyS0 by ttyS1 or ttyS2 in DEVICES="/dev/ttyS0" depending on the gps you want to use. 

Synchronizing the system clock with the gps clock.

- **Make sure that there is no instance of gpsd running already**
  
    `sudo systemctl stop gpsd.socket`

- **Synch the clocks**

    `sudo systemctl start gpsd`

- **Update the clock**

    `sudo systemctl restart ntpsec`


You can use the "timedatectl" command to see if it worked. It should say that the clock is synch.

## Wire
![](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Home/images/DB9F-1.png)
![](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Home/images/cable_emlid.png)

The base cable that came with the gps only had pin 1, 6 and 7 connected on both side. We add to connect the pin 5 on both side to be able to do the time synchronization. At the moment there is only the cable that we modified that allow pps. 


**For more info on how to configure the time synchronization click** [here](https://github.com/norlab-ulaval/Norlab_wiki/wiki/PPS)
/github.com/norlab-ulaval/Norlab_wiki/blob/main/Home/images/rosgraph_wip.png)
