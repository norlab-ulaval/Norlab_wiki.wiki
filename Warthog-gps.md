This page give details on the code and usage of the three emlid gps on the warthog.

***

# General information
There is three gps on the warthog, two emlid reach rs+ and one emlid reach rs. Each of them have a name coming from the four last digit of their serial code. By default the gps are set to UART which mean they can communicate using the RS 232 cable. Below is the name of each gps and the COM port it is using. 

* E845 ----> COM1 ----> dev/ttyS0

* 6802 ----> COM2 ----> dev/ttyS1

* C959 ----> COM3 ----> dev/ttyS2

**IMPORTANT** you will see that if you plug and unplug the cable nothing will change in the dev/ directory. Its normal, the COM port are always linked to the same tty wich is always there, it also mean that no udev rules are needed.

Placing the right gps at the right place is also important because the code use the position relative to each gps to compute the pose later. Below is a plan showing where to put the gps.

![](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Home/images/plan_gps_warthog.png)

# Charging the gps
It's  important to notice that the rs 232 cable do not charge the gps. If the source was big enough it could be possible but the COM port on the warthog pc dont output enough voltage. To charge the gps, use usb cable connected to an external source.

# Code description
The two package used are:

* [gpsx](https://github.com/norlab-ulaval/ros2GPSx/tree/warthog_gps) to read data from the gps

* [norlab_gps_compute](https://github.com/norlab-ulaval/norlab_gps_compute) to compute the data

The gpsx package is composed of gps_node, which is used to read the data from one gps and send a Gpsx message to a topic. Inside gpsx, there is a launch file emlid.launch.py used to launch everything. First of all it read the data and send it to one topic for each gps. Basicaly it launch gps_node three time and rename it and the topic linked with the name of its gps. The coordinates_converter node subscribe to those topic and convert it to epsg 2949 for x and y and z to epsg 2955 (this is a fix since epsg 2949 have no z and epsg 2955 is very close to epsg 2949). Then the coordinates_converter node publish the the value in one topic for each gps. A node named pose_compuse subscribe to those topic and, using the urdf data in tf_static, it compute the pose and publish it to warthog_gps. (not working)


![](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Home/images/rosgraph.png)

# Configuration
To change the configuration of a gps you can connect with the browser or using the emlid flow app on your phone.

***

Connect to the gps network, the password is "clearpath"

If you are using the browser enter the ip address on your browser "http://192.168.42.1/"

If you are using the emlid flow app just select the gps in the app

***

To get data from a usb connection change position 1 in serial from UART or RS-232 to USB
If you have some problem with the usb port showing, try changing the base setting to NTRIP local

This is the configuration of the gps when connected to the warthog with RS-232 cable
![image](https://github.com/norlab-ulaval/Norlab_wiki/assets/123117664/939c0f14-6039-466d-a6c0-1c7518790c2e)


