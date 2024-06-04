# Protocol day before deployment
Edit by Maxime Vaidis, 30/01/2023

## Check equipment
* Charge batteries of total stations
* Charge batteries of prisms
* Charge batteries of Raspberry Pi power bank
* Charge Warthog
* Charge Warthog remote controller
* Charge computer
* Charge 4xGPS
* Gather equipment ready to take outside

### Optional
* Charge radio
* Check screw fixation on Warthog
* Charge GoPro
* Check space on GoPro

# Protocol day of deployment

## Check list
* RP master, debugging box
* RP client (3)
* Robotic Total Station (3)
* prisms (3)
* tripods (3)
* mouse, keyboard and monitor

## ssh config

```
Host theodolite-master
   HostName 192.168.0.241
   User pi
   Port 22
```

## Setup (action to do sequentially), between 30min-1h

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

## Resection step when the setup is done

* Connect to the master Raspberry Pi by ssh
* Launch the command: roslaunch theodolite_node theodolite_prism_calibration.launch
* Answer questions given by the script
* Move the Warthog to many positions and for each position, let the warthog to be static the time of the measurements
* Take measurements all around the setup if possible, and at a range between 3m to 60m
* When the measurements are done, close the node by doing Ctrl+D !!!
* After the resection, verify if the data are saved in /home/pi/.ros/theodolite_prism_calibration.txt
* Create a folder in /home/pi/Documents and copy the file here so it will not be deleted by accident
* Resection done :)

## Taking data with total stations

* Connect to the master Raspberry Pi by ssh
* Launch the command: roslaunch theodolite_node theodolite_master.launch
* Check if the data are collected with the topic 'theodolite_data'
```
rostopic echo /theodolite_master/theodolite_data
```
* If a status 4 appear, it means one total station doesn't see the prism. Check which one is it and point it to the prism assigned
* If a status 1 appear, it means one total station isn't properly levelled. Need to level it again by eye with the bubble
* Don't forget to record the data with a rosbag commandline. Data will be on the Raspberry Pi master in rosbags !!

```
rosbag record -a
```
* Record as well all sensors data on the warthog-high-level using :
```
screen -S record
ros2 launch warthog_mapping record_sensors.launch.py
```

Tranfer rosbags from the warthog-high-level using :
```
scp -r warthog-high-level/home/robot/<rosbag-name> <your-local-path>
```

### Troubleshooting mcap rosbag2 :
```
sudo apt install ros-humble-rosbag2-storage
```

# After the deployment

## Unmount the Setup

* Once the data are collected, close the total stations
* Close the Raspberry Pi client and master
* Unmount the total stations and pack them into their boxes
* DON'T REMOVE THE PRISMS !!!!
* Close the Warthog computer
* Go back to the workshop/garage with the equipment
* Note relevant comments about the experiments done

## Calibration

* Mount one total station in the workshop/garage (don't need the Raspberry Pi)
* Put the total station at a high height
* If the prism are on the Warthog, use the jack to level up the Warthog on one side. Need to do this because the marker on the GPS are no clearly seen by the total station
* Measure each prism/marker manually with the total station
* Write every measurement on a paper (Horizontal and vertical angle, distance and all of their uncertainties)

## After calibration

* Unmount the total station
* Remove prisms on the robot and place them in the total stations boxes
* Store the robot in the workshop
* Take data of the 4xGPS
* Take the resection file in the Raspberry Pi master
* Take the rosbag of the data collected by the robot

