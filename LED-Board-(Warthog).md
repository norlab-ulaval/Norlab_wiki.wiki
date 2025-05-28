# Introduction  
Here is an in-depth comprehension of the Warthog's LED Boards. This page mainly focuses on the master iteration of the boards, as the slave is nothing but a shell incorporating only the LED control current sinks.  

# Photo Reference  
View of the chip side of the boards and port side.  

![LED Board chip side](https://github.com/user-attachments/assets/a71487c0-506c-412e-96ff-e2d3d7ce1651)  
![LED Board ports side](https://github.com/user-attachments/assets/7435ce59-1210-4e3f-9c47-954b2ee4d40a)  

# Official Warthog Reference  
See the LED board's wiring configuration [here](https://docs.clearpathrobotics.com/docs_robots/outdoor_robots/warthog/user_manual_warthog/), and below is a referenced photo of the MCU PCB.  

![pxl_20250318_150558543_720](https://github.com/user-attachments/assets/ae09d944-34cd-4464-a92f-77e79631abe8)  

# PCB Details  
An in-depth analysis of the physical characteristics of the PCB.  

## Port Details  
An overview of each connection's use and interaction with the PCB.  

### Sevcon  
The Sevcon only interacts with the K1 relays to complete its 48V loop. The CAN Bus data lines never impact the operation of the boards in any way.  

### Main  
Loops back to the MCU to communicate the state of the connected security devices.  

### I²C/CAN  
Linked to the embedded boards, this connection provides the differential I²C to be converted, as well as the CAN Bus data lines, which don't interact with any components as they are simply diverted to the Sevcon port.  

### Pump / E-Stop  
These two ports each serve as an enable line to the Main connector when they are respectively enabled. As the pump activates, the 24V signal is read by the MCU, and when the E-Stop loop is opened by a user, the MCU can detect the change to cut the enable motor line to the K1 relay.  

### Rear  
Links to the slave PCB on the back end of the robot to communicate its RGB state on three independent data lines, in addition to providing power and ground reference.  

### 48V / GND  
Power supply and earth reference.  

## Chip Details  
The Clearpath LED boards' main chips and their datasheets are provided here:  
* [PCA9685](https://cdn-shop.adafruit.com/datasheets/PCA9685.pdf)  
* [PCA9615](https://www.nxp.com/docs/en/data-sheet/PCA9615.pdf)  
* [MPU9250](https://invensense.tdk.com/wp-content/uploads/2018/10/AN-000146-v2.0-TDK_Migration_MPU_9250toICM-20948.pdf)  
* [G5LE-1-VDDC12](https://omronfs.omron.com/en_US/ecb/products/pdf/en-g5le.pdf)  

Following are the details of each of the main chips' roles on the PCB.  

### G5LE-1-VDDC12  
As seen in the PCB schematics [here](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/robots/warthog/LED%20boards.pdf), this relay is necessary to complete the loop for the 48V supply to the Sevcon motor controller. Its enable pin is controlled by the motor's input signal linked to the Clearpath custom MCU-PCB, seen in the Warthog's official documentation here. Without this motor-enable 12V signal, the Sevcon's 48V CAN Bus isn't active, preventing the robot from moving.  

### PCA9615  
The PCA9615 is widely used in differential I²C communication for its two-way conversion application. See below for the usual configuration. As seen in the detailed view of the PCB, the configuration used is of a receiver to convert the differential signal received from the MCU PCB.  

### PCA9685  
The PCA9685 is a 16-channel I²C-addressed PWM controller. It serves here to control the intensity of each RGB component of the LED board on the front and rear of each side of the Warthog.  

### MPU9250  
The MPU9250 is a 9-axis accelerometer. Its use isn't clear, but the leading theory is that it serves as a transform publisher for the swiveling of each side of the Warthog.  

# Logic Details  
As seen in the PCB schematics [here](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/robots/warthog/LED%20boards.pdf), the PWM controller can be controlled via differential I²C. It controls the MOSFETs' current sinks linked to each RGB component of every LED. This setup allows full control over the brightness and color for the front and back sides. Normally, the MCU PCB can control the state of these LED boards via the `/cmd_lights` ROS topic, but Zenoh's integration blocks this process. To recover full control over these boards without blocking the whole functionalities of E-stops, a fork in the I²C connections will need to be implemented to redirect the bus to a custom system directly linked to the upper-level computer.  




