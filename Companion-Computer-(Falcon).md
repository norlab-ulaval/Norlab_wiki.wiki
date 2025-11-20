## Introduction

Falcon is equipped with a Jetson Orin Nano that handles high-level autonomy and ROS2. This page will describe how the computer was configured and why. 


## Remote Access

The Jetson can be accessed using one of two ways: 
1. On the Doodle Labs mesh, it can be accessed at `192.168.6.100`.
2. If the radio is not meshed, a Wi-Fi access point named `norlab_falcon` should be available at the same IP.

> In both cases, there is no DHCP. You need to set your IP manually to anything in the `192.168.6.X` subnet.

The network setup was made through `nm-connection-editor` with the following settings: 

<img width="400" alt="Screenshot from 2025-11-20 15-53-40" src="https://github.com/user-attachments/assets/8395028f-6cff-4007-a1ce-5777f6f58812" />
<img width="400" alt="Screenshot from 2025-11-20 15-51-58" src="https://github.com/user-attachments/assets/85cf9c43-6460-4e8a-9359-ee35160c1db2" />

***

<img width="400" alt="Screenshot from 2025-11-20 15-52-18" src="https://github.com/user-attachments/assets/dbca6278-84b4-499b-90cd-932a369765d4" />
<img width="400" alt="Screenshot from 2025-11-20 15-52-23" src="https://github.com/user-attachments/assets/ce1ca5c1-542f-4d8d-ae81-1c0051c3100e" />

To ensure that there is no collision or interference between the radio and the access point, we made sure that they could not both run at the same time. Hence, a systemd service called `hotspot_fallback.service` is constantly checking if the Doodle Labs radio is meshed (by pinging the base station IP) and enabling / disabling the hotspot accordingly. Here is the detailed bash script and service file: 

```bash
#!/bin/bash
# service file: /etc/systemd/system/hotspot_fallback.service

RADIO_IP="192.168.0.10"       # IP of the Doodle Base Station
HOTSPOT_CONNECTION="Hotspot"  # The name of your hotspot connection profile
WIFI_INTERFACE="wlP1p1s0"

HOTSPOT_STATUS=$(nmcli -t -f ACTIVE,NAME con show --active | grep -w "$HOTSPOT_CONNECTION")
echo $HOTSPOT_STATUS

ping -c 4 "$RADIO_IP" > /dev/null 2>&1

if [ $? -ne 0 ]; then
    echo "Doodle radio not reachable, enabling hotspot..."
    if [ -z "$HOTSPOT_STATUS" ]; then
        # If hotspot is not active, bring it up
        nmcli con up "$HOTSPOT_CONNECTION"
    else
        echo "Hotspot is already active."
    fi
else
    echo "Doodle radio reachable, disabling hotspot..."
    if [ -n "$HOTSPOT_STATUS" ]; then
        # If hotspot is active, bring it down
        nmcli con down "$HOTSPOT_CONNECTION"
    else
        echo "Hotspot is already down."
    fi
fi
```
```
[Unit]
Description=Radio Fallback Service to enable WiFi Hotspot
After=network.target

[Service]
ExecStart=/home/robot/ros2_ws/src/norlab_robot/scripts/startup/hotspot_fallback.sh
Restart=always
RestartSec=15s
User=root

[Install]
WantedBy=multi-user.target
```


## ROS2 Integration

The ROS2 configuration was made following the [`norlab_robot`](https://github.com/norlab-ulaval/norlab_robot) standard to be easily reproduced in case something happens to the Jetson. 

The first requirement was to connect the flight controller (PX4) to ROS2 to read sensors and send commands to the drone. To achieve this, three options were considered: 
1. 