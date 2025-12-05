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
The LoRa module is plugged in the robotic platform main computer and using the [Waveshare SX126X LoRa Hat](https://www.waveshare.com/sx1262-868m-lora-hat.htm) module as serial device under `/dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0` to request and receive the Total Station measurements.
The installation guide and implementation details of the master can be found at [[RTS master installation]].

### Raspberry Pi Clients
There are 3 Raspberry Pi (Zero 2W) clients running Pi OS Bookworm (equivalent Ubuntu 22). The clients are interfaced with the COM port of the Total Station with a COM to USB cable under a udev rule as `/dev/theodolyte`. This system enable the recordings of measurements of the active prism at 2.5Hz and transmits it with the LoRa module to the master. A [Waveshare LC29H (DA) GPS Hat](https://www.waveshare.com/lc29h-gps-hat.htm) module (Figure 6) is used for time synchronization (PPS) of the Raspberry Pi clock.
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

A [theodolite_client](https://github.com/norlab-ulaval/theodolite_client) C++ repos was developed in order to have an executable `theodolite_client` that uses the SDK to send and receives the Total Station measurements with the master.
First an initialization need to be done by aiming at the three prisms with a single total station, which then can determine the total station position related to the robotic platform by getting the TF of the prisms, see [[Deployment of Robotic Total Stations (RTS)]] on how to deploy the system.
This node can be launched using one, two or three total station that respectively result in 3-DoF, 4DoF, 5-DoF ground-truth (WIP only 1 working for now in real-time).

A [theodolite_interface](https://github.com/norlab-ulaval/theodolite_interface)) SDK was developed in order to interface with the Total Station and send command such as track a prism on a channel, record measurements in the `/SSIServer` folder. This SDK is built upon a pre-compiled library in C++ provided to us in the `/lib` and `/share` folders. 

> ## PDF
> A report was created on June 10 2020, detailing the code implementation of the SDK: [pdf version](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Documents/theodolite_report.pdf).
</details>