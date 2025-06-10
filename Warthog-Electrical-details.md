
This page aims to clarify the low level electronic functions of the warthog robot
# overview

A detailed chart of the electrical components and their wiring inside the warthog platform
![warthog drawio](https://github.com/user-attachments/assets/1b1e4a46-5d6a-4b8e-84ee-4c75ddab5460)


# piece by piece

## Clear Path breakout PCB
As seen on the following figure the breakout pcb is the cross road of every signal communication between the center platform and each rocker. It notably serve's as a pass through for the Can Bus and an rs 232 serial connection to the high level I/O, as a power board providing both 24v and 12v in addition to being the legacy micro controller interface between the electrical system and the LLC.

![breakout drawio](https://github.com/user-attachments/assets/b0a7c070-5e4f-470b-9aa4-590f558d2b6e)

For further information on the modifications of the breakout board see the modification section bellow.


## Micro Controller Unit (Legacy component)

The MCU is a custom stm 32 plateform designed by ClearPath to fit in the DDR3 ram slot on the breakout PCB. It used to provide a link from the LLC to the LED board via micro ROS, to monitor battery state via a current loop sensor, interface with the Rc controller, correctly powering of and starting E-stop procedure as well as initiate a boot sequence for the DC DC converter. Before it's replacement, see modification section bellow, the last features still in place were to initialize the DC DC boot sequence and allow the LED to light solid red.


///////////////////place holder


## Low Level Computer
Transforms the velocity commands to Can Bus signals. see Data sheet and configurations.

## LED Boards
Click [here](https://github.com/norlab-ulaval/Norlab_wiki/wiki/LED-Board-(Warthog)) to see the detailed overview of each components and logic functions of the LED boards.

## Bilge Pump


## Sevcon




## Estop and Remote Estop



 
## Sysnergie BMS and charger




# modifications