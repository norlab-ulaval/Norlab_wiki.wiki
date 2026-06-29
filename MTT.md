# General Information

- [Owner's Manual](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/robots/mtt/OwnerManual-EN.pdf) ([French version](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/robots/mtt/OwnerManual-FR.pdf))
- [Electric Hydraulic Actuator (EHA) specs](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/robots/mtt/ElectricHydraulicActuatorSpec.pdf)


# Remote usage

<img width="966" height="741" alt="image" src="https://github.com/user-attachments/assets/1fb45a32-2532-45d0-a401-f52099d2d031" />


1. 3 s: Set Home (zero calibration). 5 s: Go to Home (deadman required). 
2. Press once, then A to start replay. Hold deadman during replay 
3. Press once to release the brake before operation. 
4. Lock articulation/COM at the current position.


# Troubleshooting steps

1. Look for the troubleshooting section in the owner's manual
2. If it does not address your problem, look in this wiki [Common Problems](#common-problems) section

# Common Problems

## Linear Actuator is stuck at one end and no longer moving


We need to release the hydraulic pressure to move the actuator by hand. There is a manual release for this specific actuator (See the [docs](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/robots/mtt/ElectricHydraulicActuatorSpec.pdf))

1. Turn off the MTT
2. Unplug both actuator cables
<img src="https://github.com/user-attachments/assets/f410d4ec-20fd-4848-8123-7c6e16ca6cbd" height="400" />

3. Unscrew the red screw underneath the actuator like on the photo below until it does not unscrew anymore
<p align="center">
  <img src="https://github.com/user-attachments/assets/cc0908a7-5b1c-46c5-a41f-94083a56ae50" height="250">
  <img src="https://github.com/user-attachments/assets/978ea1bb-60ba-46de-ae39-969073d97101" height="250">
</p>

4. Move the actuator by hand and return it to the center position
5. Screw back the red screw until it does not screw anymore
6. Plug back the two cables you unplugged
7. Turn on the MTT

