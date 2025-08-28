## Introduction 

The original Warthog batteries were replaced by the company Sysnergie (based in Sherbrooke) in October 2023. The company is a start-up, and the lab basically funded the development of their product. Keep in mind that it is a prototype, and that the employees can be contacted for any issues.

## Documentation

A preliminary User Guide (only in French) was provided by Sysnergie and is available here : [User Guide](https://ulavaldti-my.sharepoint.com/:b:/g/personal/jmfor48_ulaval_ca/EfCFFrqiQrNIkdPws4PP3NcB3X5YStDt4_TAL8Tc22-WIA?e=OO6HbK) 

> Note: If the link is not working, ask Jean-Michel Fortin.

Here are the `status` of the BMS:
* 0 = init
* 1 = Standby
* 2 = Active
* 3 = Charging
* 4 = Fault
* 5 = Shautdown

## Overview 

* The Warthog contains 16 battery modules of 48V all connected in parallel
* Each module contains 48 cells : 12S 4P
* The modules are daisy-chained for communication
* When fully charged, the ``remaining_capacity`` is around 9400 Coulombs
* Each module contains a NXP transformer that communicates with other modules through a transformer physical layer ([TPL](https://community.nxp.com/t5/Power-Management/What-does-TPL-stand-for/m-p/1025504))
* For V1.0, the cables between each module are connected with Neutric connectors
* A CAN bus (ethernet cable) is accessible to debug the state of the batteries inside the left rocker
* The charging port is also accessible inside the left rocker
* We need to keep track of the imbalance level of the batteries, if it gets too high the BMS will shut down the batteries. **The maximum imbalance level is 750 mV**, but we should never exceed 500 mV when using the robot. The reason for that is heaters will turn on when charging the batteries at a low temperature, which will draw current from the batteries and can increase the imbalance level of the batteries.
* When reaching **30% state of charge (SoC)**, we should start bringing the robot back to its charging station, we can go under 30%, but this ensures that if anything happens on the way back, the robot has enough battery charge to handle it (i.e. deep snow, getting stuck).
* **We must verify that the warthog can handle going as low as 30% SoC. The old batteries were 48V nominal, and the new ones are 43V nominal. The low-level system could have a shutdown/protection mechanism against low voltage batteries, which could impact the lowest SoC to which we can go.**
* **Suggestion: We should add the imbalance, pack temperature, soc, and pack voltage to our foxglove interfaces. This would allow us to have the information easily accessible. A screen directly on the robot displaying these information could also be useful, as we would not need a computer to access the information.**

## CAN-Bus Configuration

To communicate with the Battery Management System (BMS), we use a [PEAK PCAN-USB adapter](https://www.peak-system.com/PCAN-USB.199.0.html?&L=1). The initial driver setup on the Warthog low-level was made following [this guide](https://www.peak-system.com/fileadmin/media/linux/files/PCAN-Driver-Linux_UserMan_eng.pdf). 

In a nutshell, setup was done using the following commands: 

```
sudo apt install -y libpopt-dev dkms
```
```
cd ~/
wget https://www.peak-system.com/quick/PCAN-Linux-Driver
tar -xzf PCAN-Linux-Driver
cd peak-linux-driver-*
```
```
make clean
make netdev
sudo make install_with_dkms
```
```
sudo modprobe pcan
cd ~/
rm -rf PCAN-Linux-Driver peak-linux-driver-*
```
Since there was already a PCAN-PCI device inside the Warthog to communicate with the motor controllers, we had to configure the PCAN driver so that the USB adapter would not be given the `can0` port. To achieve this, we modified the end of the file `/etc/modprobe.d/pcan.conf`:
```
options pcan assign=peak    # <-- ADDED LINE
install pcan modprobe --ignore-install pcan
```
This way, the PCI adapter takes the `can0` slot while the USB one is given the `can32`. This can be validated using the following command: 
```
cat /proc/pcan
```
Finally, to make sure that the port is opened at startup and with the right bitrate (250000), we created a systemd service at `/etc/systemd/system/socketcan.service`. The content is: 
```
[Unit]
Description=Setup SocketCAN Interface
After=network.target

[Service]
Type=oneshot
ExecStart=/home/robot/scripts/setup_socketcan.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

This service simply executes a script located at `/home/administrator/scripts/setup_socketcan.sh`. The content is:
```bash
#! /bin/bash

# Start can32 interface with the right bitrate
sudo ip link set can32 up type can bitrate 250000
```

## ROS Driver 
We defined a custom ROS driver to monitor the state of the batteries, called `sysnergie_batteries_ros`. The source code is available here: [https://github.com/norlab-ulaval/sysnergie_batteries_ros](https://github.com/norlab-ulaval/sysnergie_batteries_ros).

It depends on the [cantools](https://github.com/cantools/cantools/tree/master) and [python-can](https://python-can.readthedocs.io/en/master/index.html) libraries.

From the SysNergie module, we receive current and voltage measurements for the whole battery pack at a frequency of 10 Hz. We also receive other measurements and health signals at a frequency of 1 Hz. For simplicity, we combine everything in a custom message called `BatteryLog`, which published on the `/battery_logs` topic every time a new message is received on the CAN Bus. 

## Debugging

### Battery Logger
If the batteries are consistently crashing, a device has been designed to logs the batteries' CAN bus (see [here](https://github.com/norlab-ulaval/CAN-bus-rpi-logger) to make a new logger in case it has been lost). To log the data simply connect a usb thumb drive, an external battery pack and the Peak Pcan usb adapter, a custom 3d printed bracket has been designed to attach the logger to the warthog (see on the Onshape account **logger_holder**)

To save the data simply execute this command on the raspberrypi `sudo systemctl restart CANbus-logging.service` to make a backup and generate the following figures in the `backups/backup_**the backup date and time**/report` directory. which you can fetch via the following command `scp -r <client-name>@<client-ip>:/home/<client-name>/backups/backup_"date time" Downloads`.
|||
|-------|-------|
| ![battery_pack_avg](https://github.com/user-attachments/assets/a93bd658-7157-4df9-a8f1-3c47b5eaf5b9) | ![sensor_0_temperatures](https://github.com/user-attachments/assets/9f16a637-64e1-4357-a09c-7ed07cb5ff57) |
| ![sensor_0_voltages](https://github.com/user-attachments/assets/4c148a4b-4c42-4bf2-b01b-dca9249903c8) | ![sensor_1_temperatures](https://github.com/user-attachments/assets/11884c47-9e4e-48fc-a726-55ad84cb5dbb) |
| ![sensor_1_voltages](https://github.com/user-attachments/assets/256282bb-4cfa-493a-8513-7981c8725b7c) | ![sensor_2_temperatures](https://github.com/user-attachments/assets/fe597c49-b1bd-4a1c-a560-16455c8412cc) |
| ![sensor_2_voltages](https://github.com/user-attachments/assets/2f777aff-0dfe-4071-b18f-862b7edc0fc0) | ![sensor_3_temperatures](https://github.com/user-attachments/assets/52352b8a-6dca-4bc8-9a0b-31fadab2a92a) |
| ![sensor_3_voltages](https://github.com/user-attachments/assets/ccb962ae-9958-4559-a42e-98953c550555) | ![sensor_4_temperatures](https://github.com/user-attachments/assets/3367d363-f270-480f-921f-eaec0efcad14) |
| ![sensor_4_voltages](https://github.com/user-attachments/assets/dad707f4-37f9-498c-aa68-d53de32f99d0) | ![sensor_5_temperatures](https://github.com/user-attachments/assets/375c532b-44f3-4e43-8b51-173f1a7fa861) |
| ![sensor_5_voltages](https://github.com/user-attachments/assets/0dae5453-cbd1-43b0-b4fb-df7df1606b10) | |








### Bus master
We use the same PEAK PCAN-USB adapter for debugging. An ethernet cable is available in the left-side rocker of the robot. We suggest using [BusMaster](https://rbei-etas.github.io/busmaster/) on Windows to view CAN frames. 

In Linux, you can use can-utils to debug the CAN-Bus. Install it with:
```
sudo apt install can-utils python-can
pip3 install cantools
```

Make sure the interface is started:
```
sudo ip link set can32 up type can bitrate 250000
```
> Note: Replace `can32` with the appropriate CAN port for your setup.

To check that the driver is working properly, you can print raw CAN messages in the terminal using:
```
candump -x can32 | grep RX
```
With `python-can` installed, you can display the CANBus messages using the following command:
```
can_viewer -c "can32" -i "socketcan"
```

To decode the messages in real-time, run this (you need the .dbc file, see [here](https://ulavaldti-my.sharepoint.com/:f:/r/personal/jmfor48_ulaval_ca/Documents/Documents/Norlab/Warthog/Batteries%20Sysnergie?csf=1&web=1&e=1TfOtm)): 
```
candump can32 | python3 -m cantools decode ./SysNergie_BMS_CAN_DB_V1_0_0.dbc
```

## Note

Based on empirical testing, the batteries should never go lower than `34 V`, otherwise the `low-level` computer will turn off. 