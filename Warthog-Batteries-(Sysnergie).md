## Introduction 

The original Warthog batteries were replaced by the company Sysnergie (based in Sherbrooke) in October 2023. The company is a start-up, and the lab basically funded the development of their product. Keep in mind that it is a prototype, and that the employees can be contacted for any issues.

## Documentation

A preliminary User Guide (only in French) was provided by Sysnergie and is available here : [User Guide](https://ulavaldti-my.sharepoint.com/:b:/g/personal/jmfor48_ulaval_ca/EfCFFrqiQrNIkdPws4PP3NcB3X5YStDt4_TAL8Tc22-WIA?e=OO6HbK) 

> Note: If the link is not working, ask Jean-Michel Fortin.

## Overview 

* The Warthog contains 16 battery modules of 48V all connected in parallel
* Each module contains 48 cells : 12S 4P
* The modules are daisy-chained for communication
* Each module contains a NXP transformer that communicates with other modules through a transformer physical layer ([TPL](https://community.nxp.com/t5/Power-Management/What-does-TPL-stand-for/m-p/1025504))
* For V1.0, the cables between each module are connected with Neutric connectors
* A CAN bus (ethernet cable) is accessible to debug the state of the batteries inside the left rocker
* The charging port is also accessible inside the left rocker
* **Always power off the robot before charging, because the batteries will shut down upon connection with the charger**

## CAN-Bus Configuration

To communicate with the Battery Management System (BMS), we use a [PEAK PCAN-USB adapter](https://www.peak-system.com/PCAN-USB.199.0.html?&L=1). The initial driver setup on the Warthog low-level was made following [this guide](https://www.peak-system.com/fileadmin/media/linux/files/PCAN-Driver-Linux_UserMan_eng.pdf). 

In a nutshell, setup was done using the following commands: 

```
sudo apt install -y libpopt-dev
cd ~/
wget https://www.peak-system.com/quick/PCAN-Linux-Driver
tar -xzf PCAN-Linux-Driver
cd peak-linux-driver-*
make clean
make NET=NETDEV_SUPPORT
sudo make install
sudo modprobe pcan
cd ~/
rm -rf PCAN-Linux-Driver peak-linux-driver-*
```

Validate installation with:
```
cat /proc/pcan
```
You should see at least one USB CAN device, probably with the `ndev = can0`. Unfortunately, it collides with the PCI-CAN adapter that is used to communicate with the motor drivers, which also used the `can0` port. To fix this, we will configure the PCAN driver to use device IDs instead of assigning incremental numbers to each CAN interface. We do this by modifying (as root) the end of the file `/etc/modprobe.d/pcan.conf`:
```
options pcan assign=peak    # <-- LINE TO ADD
install pcan modprobe --ignore-install pcan
```

Bring-up CAN NIC:
```
sudo ip link set can32 up type can bitrate 250000
```

You should now see new CAN links with `ifconfig`.


## ROS Driver 
We defined a custom ROS driver to monitor the state of the batteries, called `sysnergie_batteries_ros`. The source code is available here: [https://github.com/norlab-ulaval/sysnergie_batteries_ros](https://github.com/norlab-ulaval/sysnergie_batteries_ros).

It depends on the [cantools](https://github.com/cantools/cantools/tree/master) and [python-can](https://python-can.readthedocs.io/en/master/index.html) libraries.

From the SysNergie module, we receive current and voltage measurements for the whole battery pack at a frequency of 10 Hz. We also receive other measurements and health signals at a frequency of 1 Hz. For simplicity, we combine everything in a custom message called `BatteryLog`, which published on the `/battery_logs` topic every time a new message is received on the CAN Bus. 

## Debugging

We use the same PEAK PCAN-USB adapter for debugging. An ethernet cable is available in the left-side rocker of the robot. We suggest using [BusMaster](https://rbei-etas.github.io/busmaster/) on Windows to view CAN frames. 

In Linux, you can use can-utils to debug the CAN-Bus. Install it with:
```
sudo apt install can-utils
```

To check that the driver is working properly, you can print raw CAN messages in the terminal using:
```
candump -x can0 | grep RX
```
> Note: Replace `can0` with the appropriate CAN port for your setup.

With `python-can` installed, you can display the CANBus messages using the following command:
```
can_viewer -c "can0" -i "socketcan"
```
