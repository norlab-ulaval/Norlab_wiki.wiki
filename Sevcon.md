The motor controllers in the Warthog are Sevcon Gen4 size 2 ([User Manual](https://www.thunderstruck-ev.com/images/Gen4%20Product%20Manual%20V3%204.pdf)) and its wiring looks similar to this (should make a better version):

![image](https://github.com/user-attachments/assets/c8169101-a9a3-467d-80f1-131b91745191)

The Sevcon is the `48V` Can Bus brushless motor controller it enables precise control and conversion of the encoder data to canbus see [here](https://github.com/norlab-ulaval/warthog_sevcon_fix) norlab's patch node. The motor controller draws it's power from the main `48V` relay and the canbus module is separately powered via the `48V` on the LED-master board. To open the main relay, the low level computer's `launch_robot.service` (via CAN bus) must be alive and the `12V` motor enable signal from the E-stop loop must close the relay on the LED master PCB.

![warthog_bay drawio](https://github.com/user-attachments/assets/b9d4a366-5dbc-46e2-a9ac-bd9804207d56)


