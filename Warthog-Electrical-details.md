
This page aims to clarify the low level electronic functions of the warthog robot
# Overview

An intuitive view of the inner workings and wiring of the warthog's hardware


![basic_warthog_diagram drawio](https://github.com/user-attachments/assets/6777d2ab-e534-488e-9ba6-4e42f92eb1fd)


# Piece by piece

## Clear Path breakout PCB
As seen on the following figure the breakout PCB is the cross road of every signal communication between the center platform and each rocker. It notably serve's as a pass through for the Can Bus and an rs 232 serial connection to the high level I/O, as a power board providing both 24v and 12v in addition to being the legacy micro controller interface between the electrical system and the LLC.

![breakout drawio](https://github.com/user-attachments/assets/b0a7c070-5e4f-470b-9aa4-590f558d2b6e)

For further information on the modifications of the breakout board see the modification section bellow.

## Micro Controller Unit (Legacy component)

The MCU is a custom STM 32 platform designed by ClearPath to fit in the DDR3 RAM slot on the breakout PCB. It used to provide a link from the LLC interface to the LED board via micro ROS, to monitor battery state via a current loop sensor, interface with the RC controller, complete the estop loop and manage the powering sequence of the dc-dc converters.


![image](https://github.com/user-attachments/assets/343801e4-785c-4a02-9cf8-aac4677d52be)


## Norlab custom Led management system

The box on the image bellow contains the following components:
- [Arduino Uno](https://www.digikey.ca/en/products/detail/arduino/A000073/3476357?gclsrc=aw.ds&gad_source=1&gad_campaignid=20282404290&gclid=CjwKCAjwmenCBhA4EiwAtVjzmvHRqOVuEDY7C_IWY5mMr7xXWXpXWVkdA8sKjMyyFLMGODoBQC546xoCdVYQAvD_BwE)
- [Arduino canbus hat](https://www.digikey.ca/en/products/detail/seeed-technology-co-ltd/103030215/7650467?gclsrc=aw.ds&gad_source=1&gad_campaignid=20282404290&gclid=CjwKCAjwmenCBhA4EiwAtVjzmvBJRNFXKthv78cr6xuHbQK_Oj8M_6lKFLHTgBiEvT-Ue_tuudsyCBoCKQUQAvD_BwE)
- [Spark fun differential I²C breakout board](https://www.digikey.ca/en/products/detail/sparkfun-electronics/16988/13998111?gclsrc=aw.ds&gad_source=1&gad_campaignid=20282404290&gclid=CjwKCAjwmenCBhA4EiwAtVjzmptk5xkZQ1PVHAsQ-kfe0OdGPLCkeyLze4AY2Hdg56kiXJmB9KyhFxoCcPIQAvD_BwE)

The Arduino serves as a replacement to the clearpath mcu to control the led behavior as well as monitoring the state of the battery over can bus. To send data from the Arduino over the differential I²C bus a fork has been made directly on the board's multi signal connectors seen in the breakout PCB section.

 See [here](https://github.com/norlab-ulaval/LED-Norlab-Arduino) the code running on the Arduino as well as code examples of ROS color control. 

![image](https://github.com/user-attachments/assets/2701c4f2-5f63-43eb-a220-b2a1fa2acc9d)

## Low Level Computer
Transforms the velocity commands to Can Bus signals. see Data sheet and configurations [here](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Warthog-Low%E2%80%90Level-Setup).

## LED Boards
Click [here](https://github.com/norlab-ulaval/Norlab_wiki/wiki/LED-Board-(Warthog)) to see the LED behaviors, detailed overview of each components and logic functions of the LED boards.

## Bilge Pump

The 24 V bilge pumps situated in the bottom part of each rocker are comprised of two main parts the water sensor and the main pump. The pump is self managed, per Clearpath the water sensors activates every two minutes to detect water if water is detected the water sensor will close a relay which will connect the main pump to 24v and start to evacuate water until the water level is bellow the accepted threshold. See bellow the full schematic of the pump diagram.


![basic_warthog_diagram drawio(1)](https://github.com/user-attachments/assets/36f3adc9-3ba6-4207-b3fa-7f057373a27b)




<p float="left">
  <img src="https://github.com/user-attachments/assets/8362e1c0-185c-47de-a7e2-089b42f4b234" width="45%" style="margin-right: 5%;">
  <img src="https://github.com/user-attachments/assets/148f637a-405f-401b-a2b6-4b1b24ea23bc" width="45%">
</p>


See in the sevcon section the relay controled by the water level sensor


## Estop and Remote Estop

The E-stop circuit is composed of four physical buttons in normally-closed configuration and a remote fork in series. With this configuration when the circuit is opened by pushing on a physical button or via the remote fork the 12v E-stop circuit is opened which at first cuts the main power source of the motor and subsequently cuts the 12v motor enable signal to shutdown the canbus modules via the LED boards relay. See bellow a simplified electrical circuit of the E-stop and the different connection to the breakout pcb.


 
![Schematic_estop_2025-06-30](https://github.com/user-attachments/assets/31570d50-b8df-4b1b-a5d5-b6d76bd94bc4)




## Sevcon

The Sevcon is the 48V Can Bus brushless motor controller it enables precise control and conversion of the encoder data to canbus see [here](https://github.com/norlab-ulaval/warthog_sevcon_fix) norlab's patch node. The motor controller draws it's power from the main 48v relay and the canbus module is separately powered via the 48v on the LED-master board.

![warthog_bay drawio](https://github.com/user-attachments/assets/b9d4a366-5dbc-46e2-a9ac-bd9804207d56)

## Sysnergie BMS and charger

The sysnergie battery pack and BMS has replaced the original power supply provided by clearpath see here the datasheet and deticated page. To see the different LED related state of the battery pack see the LED board page [here](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Warthog-Batteries-(Sysnergie)).

# Modifications

As a part of porting the system to Zenoh, the MCU stopped responding to the LLC, which triggered unintended behavior like constant solid red lights. To remediate the problem, the Arduino setup was added to replace the function occupied by the MCU and enhance the diagnostic experience for the user. To remove the MCU it's remaining function had to be emulated the three remaining functions being the LED commands, the estop circuit logic and the DC-DC converter startup. To emulate the later functions electrical modifications had to be made on the breakout board. As seen on the E-stop electrical diagram the Omron G6L-1F 12v relay is controled by both the Estop loop connection and the mcu. A simple bypass of this relay enables the Estop loop to manage itself without the need of the mcu booting to allow the E-stop loop to control the Sevcon motor controler. The second electrical bypass relates to the DC-DC converter the model chosen by Clearpath incorporates an enable pin that needs to be shorted to ground to allow proper operation see picture bellow for details.



![Schematic_personal_2025-06-30](https://github.com/user-attachments/assets/6ab20ae3-2da3-48dd-9c60-bf9e50ed1d86)



 


