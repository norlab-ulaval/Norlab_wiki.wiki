<figure>
  <img src="https://github.com/user-attachments/assets/ddc21815-fa6d-4970-8726-21843ea635c5" alt="RTS Setup" width="1000" /><br>
  <figcaption><strong>Figure 1:</strong> Robotic Total Stations.</figcaption>
</figure>

---

<details open>
<summary><h2>Introduction</h2></summary>

In mobile robotics, it may be important to have reference data in order to compare and validate the results
obtained by an algorithm. This comparison is important for assessing the location of a mobile platform. Indeed,
sensors such as Global Position System (GPS) have an inaccuracy which can be several meters and cannot be a
reliable source to accurately evaluate a location algorithm. Algorithms such as Iterative Closest Point (ICP) are
more accurate, but have long-term biases which distort location.

To overcome this problem of inaccuracy measurements, some trades such topographers or surveyors use
devices called theodolite. A theodolite is a geodetic instrument supplemented by an optical instrument, which
makes it possible to measure angles in both horizontal and vertical planes in order to determine a direction.
These devices can also measure the distance of a target from them. Their angular accuracy is less than one
thousandth of a degree, and the accuracy of the distance measurement is of the order of a millimeter.

As a result, it is possible to obtain a very accurate survey of any target objects. By placing different targets
on a mobile robot, we could then get its full reference pose. These baseline data can then be used to assess ICP
accuracy and quantify its bias over time.
</details>

---

<details open>
<summary><h2>Equipements</h2></summary>

### Theodolite

The theodolite we use is a Trimble Total Station ([S7](https://trl.trimble.com/docushare/dsweb/Get/Document-751940/022516-154I_TrimbleS7_Specsheet_USL_0424_LR_SEC.pdf)). A digital tablet is attached to the theodolite (Trimble CU Controller).
This Control Unit uses the Trimble Access software allowing to control the total station, setup the leveling (bubble alignment), record measurements, etc. However, as explained in [Acquisition setup](#acquisition-setup) we don't use this tablet for data acquisition.

<figure>
  <img src="https://github.com/user-attachments/assets/e643da74-20ea-4bef-a641-c978b746aa37" alt="Trimble S7" height="500" /><br>
  <figcaption><strong>Figure 2:</strong> Trimble S7 Total Station.</figcaption>
</figure>

### Targets

In order to perform measurements, the theodolite needs a target:<br>
- The reflective foil target (Figure 3) can be placed on a sensor to measure accurately its position, we use those when computing the sensors position relative to `base_link` on the sensor rack (TF trees). Watch out when doing calibration to **set the laser to DR** (Direct Reflection) and set the **prism constant = 0mm**.

- The active 360° prism (Figure 4), is a MultiTrack Target ([MT1000](https://positioningsolutions.com/products/trimble-mt1000-active-track-prism-for-s-sps-rts-series-robotic-total-stations?srsltid=AfmBOopr3eU-f2QND3nkBuykc77YJ_wEew2_fSDyEZXsLlsSqARhQB5q)). This prism is the target tracked on our robotic plateform, the Total Station automatically tracks it and enable us to acquire ground truth trajectories. Later in the software we use a **prism constant = +10 mm**. This constant is the extra distance traveled by the laser inside the prism that is a corner cube (when you look directly at it you see your eye :wink:). The prism have between 1 to 8 channels that emits a frequency for the total station to track and stay locked into.<br>
**A single prism cost around 5,000$ so be careful with it !**

<img width="300" src="https://github.com/norlab-ulaval/Norlab_wiki/assets/123117664/112c5c70-dd97-47b0-b35a-69923aff4df3"> 
<img width="300" alt="prism" src="https://github.com/user-attachments/assets/2052622d-4fda-401b-8f38-17ff98c754c2" /><br>
<figcaption><strong>Figure 3:</strong> Reflective foil target.</figcaption><br> <figcaption><strong>Figure 4:</strong> Active 360° prism (MT1000).</figcaption>
</details>

---

<details open>
<summary><h2>Acquisition Setup</h2></summary>

For data acquisition with a total station the setup is composed of a master: the robotic platform main computer and a client: a raspberry pi zero. Both equipped with a Long Range (LoRa) module (Figure 5) for transmitting the data between the master and the client.

<figure>
  <img src="https://github.com/user-attachments/assets/e9ca69f8-acea-4d65-87d0-50a6863114a1" alt="LoRa module" height="300" /><br>
  <figcaption><strong>Figure 5:</strong> LoRa module (Waveshare SX126X).</figcaption>
</figure>

### Master
The `warthog-high-level` is using the serial device `/dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0` ([Waveshare SX126X LoRa Hat](https://www.waveshare.com/sx1262-868m-lora-hat.htm)) to request and receive the RTS measurements.
The installation guide and implementation details of the master can be found at [[RTS master installation]].

### Raspberry Pi Clients
There are 3 Raspberry Pi (Zero 2W) clients running Pi OS Bookworm (equivalent Ubuntu 22). The clients are interfaced with the COM port of the [Trimble S7](https://trl.trimble.com/docushare/dsweb/Get/Document-751940/022516-154I_TrimbleS7_Specsheet_USL_0424_LR_SEC.pdf) port through a 6 pin to USB cable under a udev rule as `/dev/theodolyte`. This system enable the recordings of measurements of the active prism at 2.5Hz and transmits it with the LoRa module to the master. A [Waveshare LC29H (DA) GPS Hat](https://www.waveshare.com/lc29h-gps-hat.htm) module (Figure 6) is used for time synchronization (PPS) of the Raspberry Pi clock.
The installation guide and implementation details of the client at [[RTS client installation]].

> The credentials for logging in the clients are the following:
>
> • User: robot
> • Password: you know what

<figure>
  <img src="https://github.com/user-attachments/assets/45e37dc5-9b9f-4ef9-b31d-bb48a169e76a" alt="GPS module" height="300" /><br>
  <figcaption><strong>Figure 5:</strong> GPS module (Waveshare LC29H(DA)).</figcaption>
</figure>

<details>
<summary><h3 style="color:gray; margin:0;">Old setup</h3></summary>

> ### Pi master:
>  A Raspberry Pi (3 model B+) master running Ubuntu 22.04 LTS is installed in the [[Warthog]] at the `ip` the `192.168.3.7`, accessible through ssh via `warthog-rpi-master`.
> The `master` is time synchronized with the `high-level` using [[Time Synchronization (PTP)]].
> The setup and installation guide of the master can be found at [[RTS master old installation]].
> 
> The credentials for logging in the master are the following:
> 
> • User: robot
> • Password: you know what
>
> ### Pi client:
> There are 3 Raspberry Pi (3 model B+) clients running Ubuntu Mate 18.04.2. The clients are interfaced with the COM port of the Trimble S7 port through a 6 pin to USB cable. This system enable the recordings of measurements of a tracked prism from the total station to the master.
>
> The credentials for logging in the clients are the following:
>
> • User: pi
> • Password: you know what
>
> A backup of the PI is available on [bigfoot](https://132.203.26.197:5001/) NAS: RTS > RTS_backup. 

</details>

</details>

--- 

<details open>
<summary><h2>Software</h2></summary>

### Master Software

The main package running is [theodolite_master](https://github.com/norlab-ulaval/theodolite_master) on ROS2 `humble` which handles the LoRa communication of the measurements between the different total stations' clients and transmits it to the topic `/theodolite_data` as a custom message [theodolite_node_msgs](https://github.com/norlab-ulaval/theodolite_node_msgs).

A [theodolite_pose](https://github.com/norlab-ulaval/theodolite_pose) ROS2 package was developed in order to convert the measurements from `/theodolite_master` to the topic `theodolite_pose`.
First an initialization need to be done by aiming at the three prisms with a single total station, which then can determine the total station position related to the [[Warthog]] by getting the tf of the prisms on the plateform.
This node can be launched using one, two or three total station that respectively result in 3-DoF, 4DoF, 5-DoF ground-truth (WIP only 1 working for now in real-time).

## Client Software

A [theodolite_client](https://github.com/norlab-ulaval/theodolite_client) ROS2 package was developed in order to convert the measurements from `/theodolite_master` to the topic `theodolite_pose`.
First an initialization need to be done by aiming at the three prisms with a single total station, which then can determine the total station position related to the [[Warthog]] by getting the tf of the prisms on the plateform.
This node can be launched using one, two or three total station that respectively result in 3-DoF, 4DoF, 5-DoF ground-truth (WIP only 1 working for now in real-time).

A [theodolite_interface](https://github.com/norlab-ulaval/theodolite_interface)) SDK was developed in order to interface with the Total Station and send command such as track a prism on a channel, send measurements 

## SDK

The configuration of the theodolite can be done in two different ways. The easiest and fastest to implement
is using the Trimble Access application. This application is only available on Windows, but allows using all
the functionalities of the theodolite quite quickly. The second way is to use C++ code libraries that allow
communicating with the theodolite. These libraries can be used under Linux, but do not contain all the possible
features under Trimble Access.

The company Cansel has provided us a pre-completed libraries of C++ code to use some of the theodolite
features on Linux.
This repository is built upon a project that was intended to be used as a Telnet server for interfacing with a
Trimble Robotic Total Station. Its main program was modified heavily by removing the telnet server functionality and replacing it with a sequence of simple commands that are sent to the theodolite. This was
done in order to test and explore what type of interfacing could be done with the theodolites we have at the
lab, which are 3 Trimble TotalStation S7. In other words, the main program now consists of a small sequence of
commands that are sent to the theodolite before terminating.

This was implemented by Maxime Vaidis, a most recent version have been separated into 3 repositories ([theodolite_master](https://github.com/norlab-ulaval/theodolite_master), [theodolite_client](https://github.com/norlab-ulaval/theodolite_client) and [theodolite_interface](https://github.com/norlab-ulaval/theodolite_interface)):
> In the [theodolite node ROS package](https://github.com/norlab-ulaval/RTS_ROS_node_Trimble), these libraries are in the lib directory. The .h header files that use its
> libraries are in the include directory. To use these precompiled libraries, .cpp and .h files were created in the
> src directory. These files are from an SDK provided by Trimble. We will detail this in future subsections. The
> functions defined in these files will be explained, mainly those we used to obtain the data of the theodolite. The
> two main classes that we will use are Observationlistener and Ssiinstrument, present in the src directory.


### SDK

The Trimble TotalStation SSeries supports many types of communication channels, such as Bluetooth, radio,
serial, USB, WiFi, etc. However, we were not able to connect the Raspberry Pi to the TotalStation S7 via
Bluetooth or WiFi. The lab has in its possession three Trimble TDL2.4 data link radios, which connect to a
computer via Bluetooth and connect to a theodolite via 2.4 GHz radio channel. They could prove useful for
long-distance communication between the Raspberry Pi and the theodolite, but we have not been able yet to
connect them to a Raspberry Pi and use them. They currently only work with the tablet controller of the
theodolite.

This repo currently only supports communication between the Raspberry Pi and the theodolite via a USB
and TCP connection. The theodolite shows up in Linux as a USB device with idProduct: 0101, idVendor: 099e
and Trimble as manufacturers. A udev rule was created in Ubuntu Mate in order to give users access to the
theodolite USB connection. Any user in the group users can run the program and communicate with the device.
The TCP connection that was already implemented has not been used or tested.
Since the SDK was made to be used on Windows, the default classes for instantiating a communication channel
with the theodolite don’t work on Linux. The SDK supports custom communication type, as long as you define
a custom communication class which inherits from ICommunicator and implements the methods defined in the
ICommunicator interface. The classes USBCommunicator and TCPCommunicator are two implementations of
this interface. They are used in the SsiInstrument class in the Connect method.

> ## PDF
> A report was created on June 10 2020, detailing the old [RTS_ROS_node_Trimble](https://github.com/norlab-ulaval/RTS_ROS_node_Trimble) node functionalities check the [pdf version](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Documents/theodolite_report.pdf).
</details>

---

<details open>
<summary><h2>Papers</h2></summary>
</details>