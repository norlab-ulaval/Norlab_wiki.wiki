The motor controllers in the Warthog are Sevcon Gen4 size 2 ([User Manual](https://www.thunderstruck-ev.com/images/Gen4%20Product%20Manual%20V3%204.pdf)). This is the wiring configuration currently in the warthog.

![alt](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/robots/warthog/warthog_rocker_2.drawio.png)

The Sevcon is the `48V` Can Bus brush-less motor controller it enables precise control and conversion of the encoder data to CAN bus see [here](https://github.com/norlab-ulaval/warthog_sevcon_fix) Norlab's patch node. The motor controller draws it's power from the main `48V` relay and the CAN bus module is separately powered via the `48V` on the LED-master board. To open the main relay,the `12V` motor enable signal from the E-stop loop must close the relay on the LED master PCB which provides power to the CAN module subsequently, the low level computer's `launch_robot.service` to pull up the **Sevcon En** line.

![warthog_rocker drawio](https://github.com/user-attachments/assets/b9d4a366-5dbc-46e2-a9ac-bd9804207d56)


