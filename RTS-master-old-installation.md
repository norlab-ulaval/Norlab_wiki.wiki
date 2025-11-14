# Installation
To enable LoRa communication with the clients install the following packages:
```
sudo apt install dkms
cd ~/repos/
git clone https://github.com/rogerjames99/spi-ch341-usb.git
cd spi-ch341-usb
ls /dev
stty -echo raw speed 115200 < /dev/ttyACM1 && cat /dev/ttyACM1
```

# Steps to setup raspberry pi:
1. Wait for cloud-init to finish (around 2 minutes)
2. Fail for password login so:
```
sudo reboot
```
2.  Login with `user:` robot, `password:` you know what
3. Optionnal: Setup keyboard layout -> Canada International: sudo dpkg-reconfigure keyboard-configuration
# Fix ethernet connection
> More on ethernet connection: [netplan connection](https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux)
4. Modify netplan network config: 
```
sudo vim /etc/netplan/50-cloud-init.yaml
```
The file must have the following content:
```
network:
    version: 2
    renderer: networkd
    ethernets:
        eth0:
            dhcp4: true
```
Using the wired connection (`eth0`), that is the same as eduroam, we can now ssh into the rpi.

5. Try the new network configuration: 
```
sudo netplan try
```
6. Apply the modifications made to the network config file: 
```
sudo netplan apply
```
7. Execute the updates:
```
sudo apt update
sudo apt upgrade
sudo apt install network-manager
sudo apt install micro
sudo apt install nmcli
```
8. Reboot:
```
sudo reboot
```
## Now we can ssh into the rpi using `ssh robot@IP_adress`
9. To know the IP_adress use:
```
ip a
``` 
# Set static IP_adress:
[IP adress guide](https://linuxconfig.org/set-static-ip-on-raspberry-pi)

# Install ros2 humble
[Installation guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
> There is a couples of different commands for ros2 installation in rpi: [ros2 installation on rpi](https://roboticsbackend.com/install-ros2-on-raspberry-pi/)
10. Only install the `ros-base` version:
```
sudo apt install ros-humble-ros-base
``` 
11. Install colcon build and rosdep: 
```
sudo apt update
sudo apt install python3-colcon-common-extensions
sudo apt-get install python3-rosdep
sudo apt install build-essential
```
12. Source in the bash:
```
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```
13. Create ros2 workspace:
```
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```
14. Colcon build:
```
colcon build
```
15. Create symlink build file:
```
sudo micro symlink_build.sh
```
The file should look like this:
```
#! /bin/bash
rosdep install --from-paths src --ignore-src -y -r
colcon build --symlink-install
source ~/ros2_ws/install/setup.bash
```
```
sudo chmod +x symlink_build.sh
```
# Clone the packages needed:
16. First we need to create the ssh key for Github:
```shell
ssh-keygen -t ed25519 -C norlab@norlab.ulaval.ca -q -N ""
eval $(ssh-agent -s)
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
git config --global user.email norlab@norlab.ulaval.ca
git config --global user.name Norlab Team
```
Then add this ssh key in Git Hub norlab account.

17. Initialise rosdep:
```
sudo rosdep init
rosdep update
```
18. Clone total station ros2 packages:
```
cd ~/ros2_ws/src
git clone git@github.com:norlab-ulaval/theodolite_master.git -b rpi_3B
git clone git@github.com:norlab-ulaval/theodolite_node_msgs.git
```
19. Install dependencies:
```
sudo apt-get install libusb-1.0-0-dev
sudo apt-get install libwiringpi-dev
```
20. Build workspace:
```
cd ~/ros2_ws
./symlink_build.sh
```
21. Install [rmwzenoh](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Zenoh-Installation)
22. Create a service for zenoh:
```shell
sudo micro /etc/system/system/launch_theodolite.service
```
```
[Unit]
Description=Eclipse Zenoh RMW Router
Documentation=https://github.com/ros2/rmw_zenoh
After=network-online.target
Wants=network-online.target

[Service]
Type=forking
WorkingDirectory=/home/robot/
ExecStart=/home/robot/launch_zenoh.sh
KillMode=mixed
KillSignal=SIGINT
RestartKillSignal=SIGINT
Restart=on-failure
RestartSec=2
User=robot
StandardOutput=journal
StandardError=journal
SyslogIdentifier=rmw_zenohd

[Install]
WantedBy=default.target
```
23. Create a service for theodolite_master:
```shell
sudo micro /etc/system/system/launch_theodolite.service
```
```
[Unit]
Description="Warthog RPi Master theodolite startup service"
Requires=launch_zenoh.service
After=launch_zenoh.service
Wants=launch_zenoh.service

[Service]
User=robot
ExecStart=/home/robot/launch_theodolite.sh
RemainAfterExit=yes
Restart=on-failure
RestartSec=1

[Install]
WantedBy=multi-user.target
```