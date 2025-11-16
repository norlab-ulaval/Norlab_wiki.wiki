## Introduction

The drone's firmware is the code running on the flight controller (Cube Orange+) that read sensors and control motors to ensure stable flight. In the open source community, two firmware options are available: **Ardupilot** and **PX4**. Below is a quick summary of the pros and cons of each based on information from the web. 

| **Firmware** | **Pros** | **Cons** |
|------------------|----------|-----------|
| **ArduPilot** | - Very mature and stable<br>- Supports a wide range of vehicle types (rover, boat, submarine, plane, heli, multirotor)<br>- Rich features and tuning options<br>- Excellent documentation<br>- Large community and long development history<br>- Broad hardware compatibility | - More complex to configure for beginners<br>- Heavier CPU usage compared to PX4<br>- Slower adoption of some cutting-edge research features |
| **PX4** | - Modern architecture and active research ecosystem<br>- Better real-time performance and modularity<br>- Strong integration with MAVROS and ROS2<br>- Better suited for custom controllers and advanced autonomy<br>- Good simulation support (Gazebo, PX4-SITL, AirSim) | - Less legacy hardware support<br>- Limited vehicle type support compared to ArduPilot<br>- Documentation sometimes less detailed<br>- Fewer built-in, ready-to-use features (requires more configuration) |

All things considered, and after testing both stacks, we decided to stick with PX4 for it's easier configuration, cleaner documentation and active community. This page will explain all the changes to the default configuration made to Falcon. Recent params files are kept in a [**private repo**](https://github.com/norlab-ulaval/falcon_firmware_config).


## Initial Setup 


