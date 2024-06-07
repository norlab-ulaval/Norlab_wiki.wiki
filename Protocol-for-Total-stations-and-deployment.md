
# RTS Deployment list
* RP master, debugging box
* RP client (3)
* Robotic Total Station box (3)
* Batteries box (small yellow box) (3)
* Prisms (3)
* Tripods (3)
* Mouse, keyboard and monitor

***

# Day before deployment

### Check prisms screw fixation on Warthog !

### Charge equipment
1. Warthog
2. Warthog remote controller
3. Batteries of total stations
4. Batteries of prisms
5. Raspberry Pi power bank
6. GPS

***

# Day of deployment

## 0. SSH Config

```
Host theodolite-master
   HostName 192.168.0.241
   User pi
   Port 22

Host warthog-high-level
    Hostname 192.168.0.3
    User robot
```

## 1. Installation setup (action to do sequentially), between 30min-1h

* Putting all equipment outside. Let the equipment taking the temperature of outside for at least 30 min before taking measurement
* Place the reference GPS antenna in a static position and open it
* Open the computer of the Warthog and its router

> Prepare the field to set the total stations. Dig snow if possible, or find a hard ground like concrete
* Place the tripods of total station well fixed in the ground, and levelled them enough by eye
* Open the GPS place on Warthog
* Place the total stations on their tripods
* Level the total stations by eye with the bubble level
* Open the total stations
* Power each Raspberry Pi client and place them near their assigned total station. Do not connect the USB yet !
* Power the Raspberry Pi master and place it on the warthog with some tape or screw
* Level the total stations with the software first, then calibrate the compensator with the software. Finally, level again with the software
* Close the total stations and open them again without using the software (by removing the theodolite's tablet)
* Once the total stations are opened again and the Raspberry Pi are power for 2-3min, connect the Raspberry Pi client to the total station by USB
* Check if the total stations can follow their assigned prism (number on Raspberry indicates the ID of the prism)
* Check if the GPS are receiving the corrections from the reference antenna (connect to each of them independently by WiFi)
  Wifi depends on the GPS (back, front, middle and reference)
  Ip adress for each GPS: 192.168.42.1/
* Connect to the master Raspberry Pi by ssh through the Warthog or Marmotte network (ssh pi@192.168.0.241 , pwd: macaroni)
* Check if the master can obtain the data coming from the clients (use: roslaunch theodolite_node theodolite_master.launch)
* Setup done :) 

## 2. Resection step when the setup is done

1. SSH to the master Raspberry Pi named ```theodolite_master```:
```
ssh theodolite_master
```
2. Launch the ```theodolite_node``` calibration protocol using: 
```
roslaunch theodolite_node theodolite_prism_calibration.launch
```

Answer questions given by the script and move the Warthog to many positions and for each position, let the warthog to be static the time of the measurements.

Take measurements all around the setup if possible in a circular motion at a range between 3m to 60m.

3. When the measurements are done, close the node by doing Ctrl+D !!!

4. After the resection, verify if the data are saved in ```/home/pi/.ros/theodolite_prism_calibration.txt```

5. Create a folder in ```/home/pi/Documents``` and copy the file here so it will not be deleted by accident.

 Resection done :)

## 3. Data acquisition with total stations

```
ssh theodolite_master
```
1. Launch the ```theodolite_node``` on the ```theodolite_master``` :
```
roslaunch theodolite_node theodolite_master.launch
```

2. Look at the data collected in the topic ```'theodolite_data'```:
```
rostopic echo /theodolite_master/theodolite_data
```

3. Check the status index:
* Status 0: prism followed;
* Status 1: the total station isn't properly leveled;
* Status 2, 3: software bug;
* Status 4: prism not found.

## 4. Recording data

1. Record the ```theodolite_master``` data with a rosbag commandline using :

```
rosbag record -a
```
2. Launch all the sensors on the ```warthog-high-level``` using :
```
ros2 launch warthog_mapping sensors.launch.xml
```
3. Record all the ```warthog-high-level``` sensors data using :
```
screen -S record
ros2 launch warthog_mapping record_sensors.launch.py
```

## 5. Exporting data

1. Tranfer rosbags (in ROS1) from the ```theodolite_master``` using :
```
scp theodolite_master:/home/pi/<rosbag-name> <your-local-path>
```

2. Tranfer rosbags (in ROS2) from the ```warthog-high-level``` using :
```
scp -r warthog-high-level:/home/robot/<rosbag-name> <your-local-path>
```

TO DO : * Take the resection file in the Raspberry Pi master

>### Troubleshooting mcap rosbag2 :
```
sudo apt install ros-humble-rosbag2-storage
```
>## Unmount the Setup but DON'T REMOVE THE PRISMS !!!!

# After the deployment

## Calibration

1. Mount one total station in the workshop/garage (don't need the Raspberry Pi), put the total station at a high height.

>If the prism are on the Warthog, use the jack to level up the Warthog on one side. Need to do this because the marker on the GPS are no clearly seen by the total station

2. Measure each prism/marker manually with the total station, write every measurement on a paper (Horizontal and vertical angle, distance and all of their uncertainties).

### Don't forget to charge the equipment. 