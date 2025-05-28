# Introduction 
Here is an in depth comprehension of the Warthog's LED Boards, this page mainly focuses on the master iteration of the boards as the slave is nothing but a shell incorporating only the led control current sinks. 

# Photo reference 
View of the chip side of the boards and port side.

![LED Board chip side](https://github.com/user-attachments/assets/a71487c0-506c-412e-96ff-e2d3d7ce1651)
![LED Board ports size](https://github.com/user-attachments/assets/7435ce59-1210-4e3f-9c47-954b2ee4d40a)

# Official Warthogs reference
See the LED board's wiring configuration [here](https://docs.clearpathrobotics.com/docs_robots/outdoor_robots/warthog/user_manual_warthog/) and bellow is referenced a photo of the MCU PCB.

# PCB Details
In depth analysis of the physical characteristics of the PCB.

## Ports Details : 
A overview on each connection's use and interaction with the PCB.

### Sevcon
The Sevcon only interacts with the K1 relays to complete it's 48v loop the Can Bus's data lines never impact the operation of the boards in any way.

### Main 

Loop's back to the MCU to communicate the state of the connected security devices.

### I2C/CAN 

Linked to the embedded boards this connection provides the differential I2C to be converted as well as the Can Bus's data line's wich don't interact with any components as they are simply diverted to the Sevcon port.

### Pump / E-stop

These two ports each serve as an enable line to Main connector when they are respectively enabled. As the pump activate's the 24v signal is read by the MCU and when the E-stop loop is opened by a user the MCU can detect the change to cut the enable motor line to the k1 relay.

### Rear
Links to the slave PCB on the back-end of the robot to communicate it's RGB state on three independent data lines, in addition to providing power and ground reference.

### 48 / GND
Power supply and earth reference.
## Chip details
The clearpath's LED boards main chips and their datasheets are provided here:
* [PCA 9685](https://cdn-shop.adafruit.com/datasheets/PCA9685.pdf)
* [PCA 9615](https://www.nxp.com/docs/en/data-sheet/PCA9615.pdf) 
* [MPU 9250](https://invensense.tdk.com/wp-content/uploads/2018/10/AN-000146-v2.0-TDK_Migration_MPU_9250toICM-20948.pdf) 
* [G5LE-1-VDDC12](https://omronfs.omron.com/en_US/ecb/products/pdf/en-g5le.pdf)  

 
Following is the details on each of the main chip's role on the PCB.

### G5LE-1-VDDC12
As seen on the PCB schematics [here](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/robots/warthog/LED%20boards.pdf) this relay is necessary to complete the loop for the 48 v supply to the Sevcon motor controler, it's enable pin is controlled by the motor's input signal linked to the clearpath custom MCU-PCB seen on the warthog's official documentation here. Without this motor enable 12v signal the Sevcon's 48v Can Bus isn't active, impeding the robot of any movement. 

### PCA 9615
The PCA 9615 is widely used in Differential I2C communication for it's two-way conversion application see bellow the usual configuration. As seen on the detailed view of the PCB the configuration used is of a receiver to convert the differential signal received from the MCU PCB

### PCA 9685

The PCA 9685 is a 16 channel I2C addressed PWN controller it serve's here to control the intensity of each RGB components of the LED board on the front and rear of each side of the Warthog.

### MPU 9250 

The MPU 9250 is a 9 axis accelerometer, it's use isn't clear but the leading theory is that it serve's as a transform publisher for the swiveling of each side of the Warthog.

# Logic details

As seen in the PCB schematics [here](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/robots/warthog/LED%20boards.pdf) the PWM controller can be controlled via Differential I2C, it controls the mosfets current sink linked to each RGB components of every LEDs. This setup allows full control on the brightness and color for the front and back side. Normaly the MCU PCB can control the state of these LED boards via the /cmd_lights Ros topic but zenoh's integration blocks this process. To recover full control on these boards without blocking the whole functionalities of E-stops a fork in the I2C connections will need to be implemented to redirect the bus to a customs systems directly linked to the upper level computer.





