## Introduction

This page details the electronic design of Falcon, how things are powered and connected together. 


## Schematic

Below is the full electrical schematic of the drone's components in a simplified way. Specific parts are detailed in subsections below, and the original drawing is available [here](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/robots/falcon/electrical_schematics.drawio).

<img width="1000" alt="Falcon_Electrical_Schematic" src="https://github.com/user-attachments/assets/be70df69-994a-4ea5-a240-ba98496dbe25" />


## Kore Carrier Board

The Kore Carrier Board is at the center of the drone. It was chosen to simplify wiring as it includes strategically placed motor outputs, all the exposed flight controller ports, power measurements and 5/12 V DC outputs. The Cube Orange+ is screwed directly in the middle. Detailed documentation about this board is available [here](https://docs.cubepilot.org/user-guides/carrier-boards/kore-carrier-board).

The connectors used for Cube ports are [JST-GH](https://web.archive.org/web/20191003020420/http://www.jst-mfg.com/product/detail_e.php?series=105), while the carrier board power ports are [Molex Clik-Mate](https://www.molex.com/en-us/products/part-detail/5023800600).

<img width="750" alt="image" src="https://github.com/user-attachments/assets/bc7ac33b-9403-4742-ad2a-f5d6db94902d" />


## Electronic Speed Controllers

The ESC is an electronic circuit that controls and regulates the speed of a brushless DC motor. It acts as a middleman between the battery and the motor, taking signals from the flight controller to precisely adjust the motor's speed and direction. The image below shows a simplified illustration of the system. 

<img width="700" alt="image" src="https://github.com/user-attachments/assets/9e6b9a31-b9ae-4d4e-9b9b-cbfde584c92e" />

On Falcon, the ESCs are tucked inside the four arms. Since there are two ESCs per arm and space is limited, we had to shift them and adjust the wire lengths accordingly. The image below shows the wiring of the ESCs to the motors in one arm. 

* **Left**: Flight controller connection. Red and black wires are for power and are soldered on battery-connected pads. The small white/black wires are for control signals, in this case PWM from the flight controller. 
* **Right**: Motor connection. The wires are soldered together and the order of the three phases is not important, as the ESC can be reversed in the firmware.

> For ESC configuration, see the [Encountered Issues](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Encountered-Issues-%28Falcon%29#esc-badly-configured) page.

<img height="280" alt="image" src="https://github.com/user-attachments/assets/743268b7-c468-4b01-a3fc-456a599363a2" />
<img height="280" alt="image" src="https://github.com/user-attachments/assets/05d26a77-3300-401b-9102-5f7127dace9e" />


## Doodle Labs Radio

The Doodle Labs Radio requires 5V/3A DC power to operate. Hence, we did not use the integrated DC/DC of the carrier board and added a separate LM2596, connected to the battery output of the carrier board, which includes a protection fuse. The three connectors of the picture below respectively correspond to: 

* Power input
* Ethernet -> Jetson Nano
* Serial -> Cube TELEM1 (as a backup link)

The full documentation of the device is available [here](https://techlibrary.doodlelabs.com/mini-oem-dual-band-mesh-rider-radio-915-mhz-and-2450-mhz-ism-bands). 

<img height="450" alt="image" src="https://github.com/user-attachments/assets/00cf30f5-b71b-4e35-9cf4-101e5e4efbbe" />


## Jetson Orin Nano

The Jetson Orin Nano is also powered for a separate DC/DC converter, as it requires 19V/2A to operate. As mentioned above, its Ethernet port is also connected to the Doodle Labs radio to communicate with the base station. Finally, it is linked to the flight controller through a telemetry UART connection (TELEM2). 

> ⚠️ The UART on the Jetson was not strong enough to drive the RX pin of the Cube, hence we patched it with a small circuit, see [Encountered Issues](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Encountered-Issues-(Falcon)#uart-communication-between-jetson-and-pixhawk) page for details.

The full documentation of the Jetson dev kit is available [here](https://developer.nvidia.com/embedded/learn/get-started-jetson-orin-nano-devkit).


## Raspberry Pi Camera

The Raspberry Pi HQ Camera is directly powered by the Jetson's CSI connector. However, since the Jetson's CSI connector is 22-pin and the camera is 15-pin, we require an adaptor cable such as [this one](https://www.digikey.ca/en/products/detail/raspberry-pi/SC0004/12339168). Careful as there exist "Display Cables" which don't have the same pinout at all and will not work for the camera ([example](https://www.digikey.ca/en/products/detail/raspberry-pi/SC1129/21658260)).

> See [Companion Computer](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Companion-Computer-%28Falcon%29#raspberry-pi-camera-hq) page for more details about how to connect the camera to the Jetson. 