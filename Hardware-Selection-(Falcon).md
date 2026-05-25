## Introduction

Falcon's hardware was carefully selected to ensure robust and safe flight. A detailed spreadsheet listing the considered parts is available [here](https://docs.google.com/spreadsheets/d/18DHXf6h90Yzy8qGXZ-OwQqUJ2q2dH6x5QRG-g98TOSs/edit?usp=sharing).

**Quicklinks**:
* [Frame Selection](#frame-selection)
* [Motors and Propellers](#motors-and-propellers)
* [Electronic Speed Controllers (ESCs)](#electronic-speed-controllers)
* [Flight Controller](#flight-controller)
* [Companion Computer](#companion-computer)
* [GNSS Receiver](#gnss-receiver)
* [Radio Link](#radio-link)

## Frame Selection

| **Frame Size** | **Advantages** | **Drawbacks** |
|----------------|----------------|----------------|
| **Small (25 cm)** | - Cheap<br>- Aerodynamic<br>- Fast / Agile<br>- Less regulations (if < 250 g) | - Little payload capacity<br>- Space-constrained |
| **Medium (45 cm)** | - Versatile (Agility or payload)<br>- Good price/quality ratio | - Big payloads reduce flight time<br>- Not suitable for pro flight controllers |
| **Large (65 cm)** | - More stable<br>- More payload<br>- More space (sensors and processing)<br>- Suitable for long-duration flights<br>- Good wind resistance | - Less agile<br>- Expensive |

Considering **high payload** requirements and **robustness** to failures, the selected airframe is an **Octa-Quad (X8)** configuration, which consists of having eight motors on four axes, for redundancy. With this setup, the drone can still fly in the case of a motor or ESC failure and return home safely. 

<img width="350" alt="504786466-6009916c-ecbd-448c-80aa-c3b146b71e03" src="https://github.com/user-attachments/assets/e9c0ba51-2890-47d5-97fe-415c4386167f" />

In order to build fast and minimize iterations, it was preferred to buy a frame kit instead of trying to DIY something that will break. Unfortunately, there are not that many options in this regard, and especially if you add the requirement to support eight motors. In the end, the [Holybro X650](https://holybro.com/collections/multicopter-kit/products/x650-kits) frame kit was selected, with the intention to customize the motor mounts to fit two motors on each arm. 

<img width="1000" alt="holybro_x650" src="https://github.com/user-attachments/assets/9c9f5b9d-8bcd-43af-b532-d891e11071dd" />

> Note: Although the foldable arms seem like a good idea at first glance, it seems like it unscrews during flight, which can be a serious concern for long flights. I would not recommend it for a future build.


## Motors and Propellers

The following summarizes general recommendations gathered from various online sources regarding the selection of motors and propellers for a custom multirotor UAV.

#### Motor Mount Compatibility
- Motors must match the frame’s mounting pattern.  
- **Supported bolt spacing:** 16–25 mm.

#### Testing and Efficiency Considerations
- Choosing an efficient motor–propeller combination is difficult without a **thrust test bench**.  
- Focus on motors and propellers with **available thrust curves or performance data**.
- Choose brushless motors with **low internal resistance**, **good thermal dissipation**, **high-quality bearings and materials**
- Use the **largest compatible bi-blade propellers** for improved efficiency.  

#### Thrust-to-Weight Ratio
- Each motor should provide **at least 50% more thrust** than its share of the drone’s total weight.  
  - **Estimated drone weight:** 5–8 kg total.  
  - **Required thrust per motor:** 0.5-1 kg.

#### Propeller Size vs. Motor KV
| **Motor Type** | **Recommended Propeller Type** | **Performance Characteristics** |
|----------------|--------------------------------|--------------------------------|
| **Low KV** | Large diameter propellers | Higher efficiency and lift; better for endurance and payload. |
| **High KV** | Small, lightweight propellers | Suited for higher-speed or racing configurations. |

#### Environmental Resistance
- Most brushless motors feature **enamel-coated windings**, providing protection against moisture.  
- Safe to operate in **light rain** or **occasional water exposure**.

The final choice was the [MAD Components 4008 IPE (380KV)](https://mad-motor.com/products/4008-ipe-brushless-motor?VariantsId=11006) with  [16.2x5.3 Inch FLUXER Pro Glossy Carbon fiber folding propeller](https://www.mad-motor.com/products/fluxer-carbon-fiber-folding-propeller-162x53-inch?VariantsId=10165). This gives a propulsion efficiency of more than 80% at half-throttle, and a thrust-to-weight ratio of more than 2 to handle strong wind and disturbances. 

<img width="300" alt="image" src="https://github.com/user-attachments/assets/dfa4f97e-dabd-450a-833e-513594db6c34" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/74629ca6-4e2a-4c2c-920c-fcdccc03a169" />
<img width="600" alt="image" src="https://github.com/user-attachments/assets/abbee64f-5920-4e39-a9c8-1322996f5976" />


## Electronic Speed Controllers

ESCs are chosen based on the following criterion:
* Needs to be suitable for the selected motors and batteries
* Should ideally fit inside the drone's arms (inside diameter: 18 mm)
* Firmware should support bidirectional DSHOT for telemetry feedback

The selected ESCs are the ones that also come with the extended kit by Holybro, [Tekko32 F4 45A](https://holybro.com/products/tekko32-f4-45a-esc). It comes with the recent AM32 firmware, which is suitable for telemetry readings. 

<img width="300" alt="image" src="https://github.com/user-attachments/assets/b565badb-8cd3-474e-98ea-0c2b6ab864a2" />

> Note: I had some issues with the ESCs at first, as they would not spin fast enough for the drone to takeoff. See [[Encountered Issues|Encountered Issues (Falcon)]] for the details of how to modify the parameters. 


## Flight Controller

Flight controllers come in all shapes and sizes, but their purpose is always the same: **handle low-level control of the motors to achieve stable flight**. That being said, some may be more reliable than others or support different firmwares that affect their capabilities and performance.

#### Common Firmwares
Different flight controllers are compatible with various open-source or proprietary firmwares. These firmwares determine how the controller interprets sensor data, stabilizes the drone, and interfaces with higher-level navigation systems or companion computers.

Firmware | Description | Advantages | Limitations
-- | -- | -- | --
PX4 | Open-source, industry-grade flight control stack widely used in research and commercial applications. | Highly modular; supports both multicopters and fixed-wing; large community; strong ROS2 and MAVLink integration. | Requires careful tuning; more complex setup; performance may vary with hardware.
ArduPilot | Mature open-source firmware supporting a wide range of vehicles (multicopters, planes, rovers, boats, etc.). | Extremely flexible; extensive parameter control; broad hardware compatibility; proven in many field operations. | Can be overwhelming for beginners; heavier computational load on low-end hardware.
Betaflight | Optimized for racing and freestyle drones with focus on high responsiveness and agility. | Very low latency; active community; frequent updates. | Not designed for autonomous missions or heavy payloads; limited GPS and mission support.
INAV | Based on Betaflight but adds GPS navigation and waypoint support for casual use. | Good balance between manual and autonomous flight; supports basic GPS features. | Not suitable for industrial or research-grade autonomy; limited redundancy and sensor support.
DJI Proprietary (e.g., N3, A3) | Closed-source firmware optimized for DJI hardware ecosystem. | Highly reliable and plug-and-play; excellent integration with DJI payloads and telemetry systems. | Limited customization; vendor lock-in; expensive hardware ecosystem.


#### Hardware Robustness and Reliability
While firmware defines functionality, **hardware robustness** determines how reliable a flight controller will be in demanding environments. Key factors include:
* **Processor and Memory**: Professional controllers use high-performance microcontrollers (e.g., STM32H7 series) with sufficient RAM and flash to handle advanced estimation and control loops.
* **Sensor Redundancy**: Redundant IMUs, barometers, and magnetometers improve resilience against sensor drift or failure.
* Power Filtering and Isolation: Quality boards include power conditioning, over-voltage protection, and EMI shielding to prevent noise from affecting sensor readings.
* **Environmental Protection**: For professional drones, conformal coating, vibration damping, and temperature-rated components are critical for outdoor operation.
* **Connectivity and Expandability**: Extra UART, CAN, and I²C ports allow integration with GPS, companion computers, and payload controllers without reliability issues.


#### Pixhawk Family
Based on the information above, it appears that we want an FC that supports PX4/Ardupilot, has IMU and barometer redundancy and a strong processor. A very popular choice is the [Pixhawk Family](https://docs.px4.io/main/en/hardware/reference_design), which follow a common design philosophy based on the FMU (Flight Management Unit) open-hardware standard. The final choice was the [Cube Orange+](https://docs.px4.io/main/en/flight_controller/cubepilot_cube_orangeplus), as it offers most of the robustness features listed above, as well as a simplified integration with the rest of the devices through the [Kore Carrier Board](https://docs.cubepilot.org/user-guides/carrier-boards/kore-carrier-board).

<img width="700" alt="Cube Orange+ w/ Kore Carrier Board" src="https://github.com/user-attachments/assets/121608ee-c28d-4397-8f09-50fc37b7aadb" />

> Note: As explained in [[Encountered Issues|Encountered Issues (Falcon)]], I realized a bit later that the Cube Orange+ was lacking one feature that would have been interesting: support for 8 DSHOT connections. For a future build, I would recommend taking a look at the [FMUv6X-RT](https://docs.px4.io/main/en/flight_controller/nxp_mr_vmu_rt1176), which also includes and ethernet port for smoother connection to a companion computer.


## Companion Computer
Selecting the companion computer is a compromise between weight, power and connectivity. The [NVIDIA Jetson](https://developer.nvidia.com/embedded-computing) family is generally a good choice for embedded computing as it provides a CPU and a GPU in a small form factor, as well as GPIOs, CSI, USB and ethernet connectivity. We initially had a [Jetson Nano 2GB](https://developer.nvidia.com/embedded/learn/jetson-nano-2gb-devkit-user-guide) available in the lab, but rapidly faced limitations as the latest OS version available is equivalent to Ubuntu 18.04, which is not supported by ROS2. Hence, we upgraded to a [Jetson Orin Nano](https://developer.nvidia.com/embedded/learn/get-started-jetson-orin-nano-devkit), which supports Ubuntu 22.04 and provides more computing power.

<img width="400" alt="Jetson Orin Nano Dev Kit" src="https://github.com/user-attachments/assets/203cd132-e6ec-4d46-b59a-a31c76e0635c" />

Other popular options are: 
* [Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/)
* Mini PCs (e.g. [Asus NUC](https://www.asus.com/ca-fr/content/nuc-overview/))
* [ModalAI VOXL2](https://www.modalai.com/products/voxl-2)

> Note: For a future build, one could look at a more integrated FC + Computer board, such as [this one](https://docs.px4.io/main/en/companion_computer/holybro_pixhawk_jetson_baseboard).

## GNSS Receiver
When selecting a GNSS receiver for a UAV, several key technical aspects determine the achievable accuracy, reliability, and integration effort. Below are the most important criteria based on our design requirements and industry best practices.

* **RTK / PPK support**: must be able to receive RTCM corrections for real-time RTK and record raw observables for PPK post-processing.
* **Compatibility with Reach RS3 (base)**: the Reach RS3 (our current base station) can act as an RTK base and transmit standard RTCM correction streams or local NTRIP corrections. Any receiver that accepts RTCM3 or NTRIP corrections should work fine.
* **Dual-band (L1/L2) preferred**: dual-frequency reduces multipath and speeds RTK convergence. L1/L2 is preferred for current operational stability whereas L5 is still rolling out in some constellations. It should also support the four main satellite constellations (GPS, GLONASS, Galileo, Beidou). 

Based on these criteria, and its low price point, the selected GNSS receiver is the Holybro [H-RTK ZED-F9P Rover](https://holybro.com/products/h-rtk-zed-f9p-rover?srsltid=AfmBOopbig1GN0qylXtZv0muF2dQ-ZhX4D0A_VXk-BIorDjTyuQ3HRPY). It connects to the flight controller easily via DroneCAN and it has an integrated antenna and compass. 

<img width="400" alt="Holybro H-RTK ZED-F9P Rover" src="https://github.com/user-attachments/assets/5bd27397-8baf-4f16-81d0-71365e5c0501" />


## Radio Link

The radio link is the device that allows the drone to communicate with a base station to transmit control inputs, feedback and payload data. There exist a plethora of methods to achieve this, as it can be handled by three different devices or combined in one. A UAV is usually equipped with: 

* **RC Receiver**: to receive control inputs from a remote, see [here](https://docs.px4.io/main/en/getting_started/rc_transmitter_receiver).
* **Telemetry Radio**: provide a wireless MAVLink connection between a ground control station, to tune parameters in flight, inspect telemetry in real-time, change a mission on the fly, etc. ([Link](https://docs.px4.io/main/en/telemetry/))
* **Video Transmitter**: a high bandwidth data link that can stream images and other sensor data in real-time. 

Coincidentally, the lab was in the process of acquiring a set of [Doodle Labs](https://doodlelabs.com/) mesh radios for communication between our ground robots. These radios were initially intended for UAVs, and can transmit **control  inputs**, **telemetry data** and **heavy sensor data**, like camera streams, in a single device. We got a [Mesh Rider Mini OEM](https://doodlelabs.com/product/mini/) which can provide a 80 Mbps data link up to 50 km distance. This device is currently used for telemetry and ROS2 communication.

<img width="400" alt="Doodle Labs Mini" src="https://github.com/user-attachments/assets/41ba38aa-f5a0-4b83-85ea-c2dc70b87889" />
