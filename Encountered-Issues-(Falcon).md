
## ESC Badly Configured
Out-of-the-box, the Tekko32 ESCs were not properly configured for the selected motors, hence the motors would spin, but never enough to takeoff. Specifically, the ESC's firmware needs to be aware of the number of poles, as well as the kV rating of the motor to operate properly. However, changing the configuration was not a walk in the park, as [pass-through configuration](https://ardupilot.org/copter/docs/common-blheli32-passthru.html#pass-through-support) with the flight controller was not working (see [DSHOT Problems](#dshot-problems) below).

As an alternative, I followed [this tutorial](https://github.com/am32-firmware/am32-wiki/blob/main/docs/guides/Arduino-PC-Link.md) and did the following steps:
* Flash an Arduino Nano with BLHeli bootloader using [BLHeliSuite32](https://github.com/bitdump/BLHeli). 
* Connect this Arduino to the ESC (GND -> GND and D3 -> PWM) and to a PC via USB. 
> Note: If using an Arduino UNO, connect to pin D11 instead of D3.
* Use [AM32 Configurator](https://am32.ca/configurator) to adjust the parameters like so: 

<img width="537" alt="ESC Configuration" src="https://github.com/user-attachments/assets/d5dadca4-db1f-42e9-8612-aa5b970a0c12" />


## DSHOT Problems
Newer ESCs like the one we use support firmwares such as BLHeli32 or AM32 (our case), which is interesting as they can communicate more infos to the flight controller through the [Bidirectional DSHOT](https://ardupilot.org/copter/docs/common-dshot-escs.html) protocol. However, disappointed was I when I read this information:

> The 8 “MAIN” outputs of autopilots using an IOMCU (like PixHawk and Cube), cannot be used for DShot. On these autopilots, only the additional “AUX” outputs support DShot. If you attempt to set a “MAIN” output to DShot, then normal PWM output will occur, even though it has been set to a DShot protocol.

The ESCs are currently connected to the MAIN outputs, which mean they don't support DSHOT at all. We could connect them to AUX outputs instead, but there is 8 motors and 6 AUX ports...

One solution for a future iteration of the drone would be to get aa flight controller that supports 8 DSHOT connections, like [this one](https://docs.px4.io/main/en/flight_controller/nxp_mr_vmu_rt1176).


## UART communication between Jetson and Pixhawk

The Jetson dev-kit carrier boards (Xavier NX, Orin Nano, etc.) use an auto-direction level shifter (TXB0108 or similar) on the GPIO/UART lines that has very weak DC drive. That translator will not reliably drive a line that already has relatively strong pull-ups/pull-downs (the TXB0108 datasheet warns external pull resistors must be > ~50 kΩ). Cube/telemetry ports on Pixhawk/Cube have pull resistances that can be much lower, so the Jetson’s TX never pulls the line to a valid logic low/high for the Cube. 

To fix that, we put two transistors in a push-pull configuration on the Jetson's TX pin directly on a custom connector, see image below. 

<img width="500" alt="UART Shenanigans" src="https://github.com/user-attachments/assets/b2f795f7-fd44-484c-992d-cfaaf0e0d442" />


## Raspicam Not Detected
TODO
