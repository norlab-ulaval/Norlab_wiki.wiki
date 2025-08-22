# Norlab light control

**See [here](https://github.com/norlab-ulaval/LED-Norlab-Arduino) repository controlling the arduino and ros examples**

To regain control of Clearpath's LED panel, see here an in depth analysis,a custom arduino nano/stm32 PCB was produced. See bellow detailed schematics of the PCB and follow this link to edit the file. On the PCB three different structures are implemented through the following integrated circuits:

- **PCA 9615** to enable differential to single i2C conversion
- **MCP 2515** and TJA 1050 for can bus communication to monitor the batteries state of charge(soc) and general state
- **FTDI FT232RL** USB to UART conversion to be able to initiate serial communication without having to reset the micro controller

**For full details on the LED PCB see [here](https://github.com/norlab-ulaval/Norlab_wiki/wiki/LED-Board-(Warthog))**


<img width="1046" height="734" alt="Norlab_mcu" src="https://github.com/user-attachments/assets/74fbb97d-caab-4403-b329-a15c917ea24c" />

**Note that the current pcb in the warthog is the v1.0 and the necessary modification were made on v2.0**

![Norlab_mcu](https://github.com/user-attachments/assets/43e71043-c72d-4820-a8cb-92ec976921ca)






# Prototype

**This is the primitive version of the PCB**

The box on the image bellow contains the following components:
- [Arduino Uno](https://www.digikey.ca/en/products/detail/arduino/A000073/3476357?gclsrc=aw.ds&gad_source=1&gad_campaignid=20282404290&gclid=CjwKCAjwmenCBhA4EiwAtVjzmvHRqOVuEDY7C_IWY5mMr7xXWXpXWVkdA8sKjMyyFLMGODoBQC546xoCdVYQAvD_BwE)
- [Arduino canbus hat](https://www.digikey.ca/en/products/detail/seeed-technology-co-ltd/103030215/7650467?gclsrc=aw.ds&gad_source=1&gad_campaignid=20282404290&gclid=CjwKCAjwmenCBhA4EiwAtVjzmvBJRNFXKthv78cr6xuHbQK_Oj8M_6lKFLHTgBiEvT-Ue_tuudsyCBoCKQUQAvD_BwE)
- [Spark fun differential I²C breakout board](https://www.digikey.ca/en/products/detail/sparkfun-electronics/16988/13998111?gclsrc=aw.ds&gad_source=1&gad_campaignid=20282404290&gclid=CjwKCAjwmenCBhA4EiwAtVjzmptk5xkZQ1PVHAsQ-kfe0OdGPLCkeyLze4AY2Hdg56kiXJmB9KyhFxoCcPIQAvD_BwE)

The Arduino serves as a replacement to the clearpath mcu to control the led behavior as well as monitoring the state of the battery over can bus. To send data from the Arduino over the differential I²C bus a fork has been made directly on the board's multi signal connectors seen in the breakout PCB section.

 See [here](https://github.com/norlab-ulaval/LED-Norlab-Arduino) the code running on the Arduino as well as code examples of ROS color control. 

![image](https://github.com/user-attachments/assets/2701c4f2-5f63-43eb-a220-b2a1fa2acc9d)
