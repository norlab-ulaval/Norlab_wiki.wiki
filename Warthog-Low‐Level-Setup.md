This page explains the step we went through to configure the Warthog's Low-Level computer on ROS2 Humble and interface it with all the components. In general, we used the scripts provided in [this tutorial](https://docs.clearpathrobotics.com/docs/ros/installation/robot), but we preferred to run the commands one by one to understand what it does. 


## Install Ubuntu 22.04
1. Download the image from [here](https://releases.ubuntu.com/jammy/).
2. Flash a USB key with the image.
3. Plug it in the computer.
4. Boot computer and enter BIOS by pressing ESC.
5. Once in BIOS, boot on the USB key from the "SAVE AND EXIT" tab. 
6. Install Ubuntu normally.
7. Remove the USB key once finished.


## MCU Firmware update
We followed the guide [here](https://docs.clearpathrobotics.com/docs/ros/installation/robot/#firmware-update) to update the firmware. The steps are the following: 

1. Install Clearpath Firmware package on your laptop:
```bash
sudo apt install ros-humble-clearpath-firmware
```
2. Place the MCU in bootloader mode by pressing "BT0" button during boot.
3. Plug a micro-USB cable between the MCU and your laptop.
4. Run the Clearpath firmware flash tool:
```bash
source /opt/ros/humble/setup.bash
ros2 run clearpath_firmware flash
```
5. Select your platform, the script will flash the firmware automatically.
6. Power cycle the robot. 


## Environment setup 
Most of the environment setup can be done with the Clearpath script available here: 
```bash
wget -c https://raw.githubusercontent.com/clearpathrobotics/clearpath_computer_installer/main/clearpath_computer_installer.sh && bash -e clearpath_computer_installer.sh
```
We suggest to use the pre-configured settings for Warthog. 

### Network
The network needs to be configured properly for the computer to communicate with the MCU. Clearpath provide a convenient script to set it up. Follow steps [here](https://docs.clearpathrobotics.com/docs/ros/installation/robot#network-configuration) or else:
```bash
sudo apt install python3-clearpath-computer-setup
sudo clearpath-computer-setup
```

### CAN
The CAN bus is necessary to communicate with the motor controllers. To give the user the right to communication over CAN bus, you first need to add `<user>` to the `dialout` group.
```bash
sudo usermod -aG dialout <user>
```

When the `sevcon_traction` node is launched, is you get heartbeat errors, make sure to remove the E-Stop on the robot and the remote to allow the MCU to communicate with the motor controllers.

The configuration of the CAN bus for the batteries is detailed in [[Warthog Batteries (Sysnergie)]].

## TODO 

1. Migrate Jetson to Humble (enable RTC clock)
1. Add teleop_twist_joy and twsist_mux
