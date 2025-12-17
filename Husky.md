# Software

- Computer: [Dell OptiPlex 3070 i7](https://www.pcliquidations.com/p143635-dell-optiplex-3070-micro?&gad_source=1&gclid=CjwKCAjw1K-zBhBIEiwAWeCOFw1kVj7JV-TT4eYnA2a6WGt8xvBf4rz1_fMHfZDJ_sYQCK-RYPWSRRoC20QQAvD_BwE).
- Switch: [Netgear GS308E](https://www.amazon.ca/Netgear-GS308E-100NAS-Gigabit-Ethernet-Managed/dp/B07PLFCQVK/ref=sr_1_6?dib=eyJ2IjoiMSJ9.AnqxZMNElwzLfJjnKSXKUUPSrqcmS9SMQI5ZZ76eDIEUmT_54LYElw-qiyswck69BpjXFAbZyk5R7qbiAubXP4ak3JXWGnlbttUpqcscgWQopk_nnPhMnWyp7cZT5WKw_n8BaNgNoRWr0ySYIrbt4JWHXkHWQOsF8evhC7DSxWvkz4XNlTG2TIzyBR8pe3gt2DaYefBjuEoc7N8VvfLckXPZp5iea6_nh6na3J1Ui5e8kNIctwD4_PrR-ZfN5loGhEgsuuW-c6q2sQ8hul-_fzWf6flcHKE1Eushhv6ARmQ.3dffxXcfZgWy8VQkWp88sNCtUouuWcnsHu9ln0BJTrI&dib_tag=se&hvadid=667095741103&hvdev=c&hvlocphy=9000264&hvnetw=g&hvqmt=e&hvrand=4022682840498774955&hvtargid=kwd-456103505461&hydadcr=23341_13656906&keywords=netgear+gs308e&qid=1718371987&sr=8-6)

## Network

<img src="https://github.com/norlab-ulaval/Norlab_wiki/assets/123117664/76a89097-d82a-42f9-93ba-485cbc3f821b" alt="Husky Network"  width="600"/>

Currently the switch, with the camera connected to it is not plugged in !
The switch is not used to do the routing between the lidar subnet (192.168.1) and the robot subnet (192.168.7) because the switch itself can not do the routing due to the model. After couple hours and the help of chat, it seems that the computer has a VLAN 14 that is use specifically to talk with the 192.168.1 and its normal ip adress that is 192.168.7.2. 

The vlan is in (to show: ip -4 addr show enp1s0.14) 

enp1s0.14@enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    inet 192.168.1.102/24 brd 192.168.1.255 scope global noprefixroute enp1s0.14
       valid_lft forever preferred_lft forever

To create temporary a Vlan: 

On husky: 
```
sudo ip link add link enp1s0 name enp1s0.14 type vlan id 14
sudo ip addr add 192.168.1.102/24 dev enp1s0.14
sudo ip link set enp1s0.14 up
```
On the switch side: 

> VLAN settings
> > Create VLAN ID 14
> Add:

> PC port → Tagged (T)

> > LiDAR port → Untagged (U)

> > Set PVID = 14 on LiDAR port

If you can ping the lidar, make the change permanent by refering to the vlan14:

```
sudo micro /etc/netplan/90-NM-56a31287-3be5-44c0-afa6-b574bb47f6cc.yaml 
```


Diagram saved at : [Husky_network.drawio](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Documents/Husky_network.drawio)

## Workspace
```
.
├── Desktop
│   └── credentials.txt
├── libraries
│   ├── libnabo
│   ├── libpointmatcher
│   ├── norlab_controllers
│   └── norlab_icp_mapper
└── ros2_ws
    ├── build
    ├── install
    ├── log
    └── src
         ├── audio_common
         ├── drive
         ├── husky
         ├── imu_tools
         ├── joint_speed_filter
         ├── libpointmatcher_ros
         ├── LSC16
         ├── norlab_controllers_ros
         ├── norlab_icp_mapper_ros
         ├── norlab_imu_tools
         ├── norlab_robot
         ├── norlab_xsens_driver
         ├── odom_to_pose_converter
         ├── pointcloud_motion_deskew
         ├── service_caller
         └── wiln
```

Norlab robot is a general package that's shared between all robots using ROS in the Northern Robotics Laboratory: [norlab_robot](https://github.com/norlab-ulaval/norlab_robot).

***

# Sensors

 Sensor        | Brand           | Model           
 ------------- | --------------- | ---------------
 Lidar         | Leishen         | [LS-C16](https://www.leishenlidar.com/lidar-sensor-products/cx-series-surround-lidar/)             
 IMU           | Xsens           | [MTI-100](https://www.movella.com/products/sensor-modules/xsens-mti-100-imu)          
 Camera (x6)   | Basler          | [a2a1920-51gcpro](https://www.baslerweb.com/en/shop/a2a1920-51gcpro/)
 Microphone    | Audio-Technica  | [ATR4650-USB](https://www.audio-technica.com/fr-ca/atr4650-usb)
 Depth Camera  | Intel Realsense | [D435](https://store.intelrealsense.com/buy-intel-realsense-depth-camera-d435.html)

***

# Mechanical

## Motors

The Husky utilizes [MMP S22-346F-24V GP52-079](https://midwestmotion.com/products/brgp/24v/50-59rpm/200-265inlb/MMP%20S22-346F-24V%20GP52-079.pdf) motors with the following parameters :

![Husky Motor](https://raw.githubusercontent.com/norlab-ulaval/Norlab_wiki/main/robots/husky/husky-motors.png)

## Encoders

The motors are sharing a shaft with [these encoders](https://midwestmotion.com/encoders.html).
These encoders have the reference [US Digital E2-1024-375-IE-D-G-B](https://www.usdigital.com/products/encoders/incremental/kit/e2/?q=E2-1024-375-IE-D-G-B)

## Drivers

The Husky is equipped two [MDL-BDC24](https://www.digikey.ca/en/products/detail/texas-instruments/MDL-BDC24/2184732) motor drivers in a controller / device configuration. Communication between both drivers is done through a CAN bus (120 ohm resistors are plugged on each side), while communication with the main onboard computer is done through a serial port.

***

## Mechanical Details 

* `Baseline: 0.55 m`
* `Wheel radius: 0.165 m`

***
