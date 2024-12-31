This tutorial describes setting up Precision Time Protocol (PTP) for time synchronization on your robot.
We assume the IEEE standard 1588 and that your robot is running some version of Linux.
You can use the information in this guide to either synchronize two or more computers or a sensor (typically a lidar) with your computer.
If you want to synchronize your computer with a global time, refer to the:
- [NTP tutorial](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Time-Synchronization-%28NTP%29) for internet sync
- [PPS tutorial](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Time-Synchronization-%28PPS%29) for GNSS sync

# Precision Time Protocol (PTP)
PTP is a time synchronization protocol that enables microsecond-level precision, which is a couple of magnitudes better than NTP.
When synchronizing two clocks, we need to account for two error components:
- Clock offset
- Clock drift

PTP accounts for both by periodically exchanging data packets (typically over Ethernet) between the master and client devices. 
Clock synchronization is essentially a control problem, so don't be surprised when you encounter terms such as the PID controller when reading PTP specifications. As a general rule, you should not place any networking devices, such as routers and switches, between the devices you want to synchronize unless they are PTP-enabled. Switches and routers can introduce additional jitter and delays that are not constant, and the synchronization quality can degrade due to these factors.

![PTP diagram](https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Home/images/ptp.png)

## Installation
Install necessary packages:
```shell
sudo apt update
sudo apt install ethtool
```
Use `ethtool -T <interface_name>` to check if an interface supports PTP. It should return something like:
```shell
Time stamping parameters for enp6s0:
Capabilities:
	hardware-transmit
	software-transmit
	hardware-receive
	software-receive
	software-system-clock
	hardware-raw-clock
PTP Hardware Clock: 3
Hardware Transmit Timestamp Modes:
	off
	on
Hardware Receive Filter Modes:
	none
	all
```
So, we see that both the hardware and software PTP clocks are supported.
If your interface only offers `software-system-clock`, you might still continue this guide.
However, note that you won't achieve the microsecond-level precision, so maybe consider using a different ethernet port.
If your interface supports neither software nor hardware timestamping, get a new computer.

Now that we know we can use PTP, download and install `linuxptp`. While it is possible to use `apt` package, the preferred way is to download the newest release from GitHub. `apt` repositories are unfortunately outdated.
```bash
git clone -b v4.4 git@github.com:richardcochran/linuxptp.git
cd linuxptp
make
```
❗️For the sake of brevity, the command `ptp4l` will always be a shortcut for the `ptp4l` executable located in the directory where you installed `linuxptp`, e.g. */home/user/libraries/linuxptp/ptp4l*.

## Running Local Master Clock
Devices connected to the same network and using PTP decide which one is the Master clock with a priority parameter, located in a configuration file. Copy the file located in *linuxptp/configs/default.cfg* to your desired location, for example *norlab_robot/scripts/config/ptp4l.conf*.
Open the file and change the value of the `clockClass` parameter:
```text
clockClass     256 -> 128
```
The lower number means a higher priority. Since we will not modify the `clockClass` value for any other devices, this computer will become the Master device.

> ℹ️ Always check your sensor's documentation for the exact priority number it uses. While most sensors use the default value of 256, manufacturers sometimes have different ideas.

With the configuration file updated and saved, we can launch our `ptp4l` instance with

```shell
# hardware-timestamping
ptp4l -i <your_interface> -m -l 7 -f norlab_robot/scripts/config/ptp4l.conf
```
Update the interface value to match your computer. The `-m -l 7` flags are for debugging. Finally, we specify that we want to use the configuration file we just modified. If your interface supports only `software-clock` add the `-S` flag:
```shell
# software-timestamping
ptp4l -i <your_interface> -m -l 7 -f norlab_robot/scripts/config/ptp4l.conf -S
```

While the `ptp4l` command manages the PTP protocol on our specified network interface, it typically uses the `hardware-clock` soldered on that interface. We also need a way to synchronize this `hardware-clock` with our Linux system time.

> ℹ️ You can skip this section if you only use the `software-clock` option.

### Syncing system time with PTP
`phc2sys` is another utility that we installed as part of the `linuxptp` package.
It is a program that synchronizes two or more clocks, in our case, the system time and the `hardware-clock` on the ethernet interface.
Again, from now on, the command `phc2sys` refers to the `phc2sys` executable located in the directory where you installed `Linux PHP`, e.g., */home/user/libraries/linuxptp/phc2sys*.
Run
```
phc2sys -w -s CLOCK_REALTIME -c <your_interface> -R 100
```
to synchronize time between the `source` system clock `CLOCK_REALTIME` and the `client` clock on your ethernet interface.
The `-w` flag makes the service wait for `ptp4l`.
The synchronization will run at 100 Hz. Now, our time synchronization diagram looks something like this:
```text
Linux -> (phc2sys) -> ethernet interface -> (ptp4l) -> network
```
In the next section, we will add a client device connected to the network that uses the master's clock as a time reference.

## Running `ptp4l` on the client device
Depending on what your client device is, you will need to take different steps to make time synchronization work on the other side.

### I want to synchronize another computer
In this case, follow all the steps you did for the Master computer.
However, do not modify the `clockClass` value. Instead, change the `clientOnly` flag:
```text
[global]  
clientOnly      0 -> 1
```
and run `ptp4l` on your client computer with
```shell
ptp4l -i <your_interface> -m -l 7 -f norlab_robot_on_computer2/scripts/config/ptp4l.conf
```
If you need to synchronize time between the `hardware-clock` on the ethernet interface and the Linux system time, use `phc2sys` again, you invert the `source` and `client` devices:
```
phc2sys -w -s <your_interface> -c CLOCK_REALTIME -R 100
```
Now, our network diagram may look like this:
```text
Linux -> (phc2sys) -> ethernet interface -> (ptp4l) -> ethernet -> (ptp4l) -> ethernet interface -> (phc2sys) -> Linux
---------------------Master---------------------------             ---------------------Client------------------------
```

### I want to synchronize a sensor
Depending on the sensor you use, you will need to activate PTP in either the sensor's web interface, configuration app, when flashing firmware etc.
With the sensor being connected to our master computer, the time synchronization should work without any further tweaking.
Most sensors also provide some kind of status and feedback on whether the time synchronization worked or not.
Synchronizing a single sensor with our computer, the network diagram might look like this
```text
Linux -> (phc2sys) -> ethernet interface -> (ptp4l) -> ethernet -> ??? -> sensor's internal clock
---------------------Master---------------------------             ------------Sensor------------
```

### I want to synchronize multiple devices with my Master clock
Having multiple devices that all need a consistent time source is a common scenario in robotics.
For example, we might have a robot with multiple computers and multiple sensors.
For simplicity, we will assume that all sensors supporting PTP are connected directly to the Master computer, e.g., there are no intermediate layers. In PTP terminology, these intermediate layers are called Boundary clocks.

> ℹ️ Alternatively, you can also get a PTP-enabled switch and connect all devices to it. We received recommendations for [this brand](https://www.planet.com.tw/en/product/igs-20160hpt-v4?c1=power-over-ethernet&c2=industrial-power-over-ethernet&c3=din-rail-l3-ring-managed-gigabit-poe-switch).

Following our previous advances, let's say we want to combine the case with a secondary computer and a sensor, both synchronized with the Master clock. Our desired network diagram might look like this:
```
---------------------Master---------------------------             ---------------------Client------------------------
Linux -> (phc2sys) -> ethernet interface1 -> (ptp4l) -> ethernet -> (ptp4l) -> ethernet interface -> (phc2sys) -> Linux

Linux -> (phc2sys) -> ethernet interface2 -> (ptp4l) -> ethernet -> ??? -> sensor's internal clock
                                                                   ------------Sensor------------
```
Easy, right? Well, unfortunately not, because we can't have multiple instances of `ptp4l` running at the same time.
Instead, we will need to go back to the Master `ptp4l` configuration file. At the end of the file, add all interfaces you want to use:
```text
# Client computer
[ethernet interface1]

# Sensor
[ethernet interface2]
```
Then, run the `ptp4l` command, this time without explicitly specifying the interface name, as we do it in the config file instead.
```shell
# hardware-timestamping
ptp4l -m -l 7 -p /dev/ptp2 -f norlab_robot/scripts/config/ptp4l.conf
```
Notice the `-p /dev/ptp2` flag. This tells `ptp4l` that all ethernet interfaces use the same `hardware-clock`.
Despite this, based on my experience, you will still need to run a `phc2sys` instance for each of your devices.
> ℹ️ If you use `software-timestamp`, no `-p` flag or `phc2sys` are needed.

Sometimes, your sensors require different PTP parameters. In that case, you can also add interface-specific parameters to the config file:
```text
# radar has no extra config
[enp1s0f0]

# lidar has a different delay mechanism
[enp5s0]
delay_mechanism		P2P
```
For a full `ptp4l` config file example, check the Warthog high-level file [here](https://github.com/norlab-ulaval/norlab_robot/blob/warthog-stable/scripts/config/ptp4l.conf).

# Launch everything on startup
When you are confident in your system's ability to synchronize time, you can set up all commands to start on startup with `systemd` services.
> 🆘 If you need some more help figuring out why your clocks don't sync, check the **debugging** section at the end of this guide.

### ptp4l
Create a service file:
```shell
sudo touch /etc/systemd/system/ptp4l.service
```
With the following content:
```text
[Unit]
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=ptp4l -m -l 7 -p /dev/ptp2 -f norlab_robot/scripts/config/ptp4l.conf

[Install]
WantedBy=default.target
```
> ‼️ The `ptp4l` command must be replaced by the full path to your `linuxptp` installation directory

Similarly, we will create a service file for each of our `phc2sys` instances:
```shell
sudo touch /etc/systemd/system/phc2sys_device1.service
```
With the following content:
```text
[Unit]
After=ptp4l.service network-online.target
Wants=ptp4l.service network-online.target

[Service]
ExecStart=phc2sys -w -s CLOCK_REALTIME -c <your_interface1> -R 100

[Install]
WantedBy=default.target
```
> ‼️ Once again `phc2sys` command must be the full path to the executable inside of the `linuxptp` directory

Restart the systemd daemon and enable the newly created services with
```shell
sudo systemctl daemon-reload
sudo systemctl enable ptp4l phc2sys*
sudo systemctl restart ptp4l phc2sys*
```
Now repeat the procedure on your client computers.


***

🎉🎉🎉 Congratulations, you successfully completed the PTP time synchronization guide!
Now that your robot is **locally** synchronized check the [NTP](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Time-Synchronization-%28NTP%29) and [PPS](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Time-Synchronization-%28PPS%29) guide to learn how to get a **globally** consistent time, either from the internet or a GNSS receiver.
You can also continue reading to learn more about `leap seconds` and why your devices (might) have a constant offset of about 38 seconds.
If you continue scrolling, you find some useful debugging tips and tricks.
But before that, here are some relevant links where you can find out more about this fascinating subject:
- Manpage [ptp4l](https://linuxptp.nwtime.org/documentation/ptp4l/)
- Manpage [phc2sys](https://linuxptp.nwtime.org/documentation/phc2sys)
- Ouster has a good [starter guide](https://static.ouster.dev/sensor-docs/image_route1/image_route2/appendix/ptp-quickstart.html)
- RedHat has a [similar guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/system_administrators_guide/ch-configuring_ptp_using_ptp4l)
- [Stereolab's page](https://www.stereolabs.com/docs/sensors/time-synchronization) on time sync

# Leap seconds
`ptp4l` with hardware timestamps announces the time on the PTP scale.
This scale is continuous and corresponds to the TAI scale (atomic).
The PTP hardware clock needs to be synchronized with the system clock, which is the role of the `phc2sys` utility.
However, system time uses the UTC standard, which is off from TAI by a few tens of seconds.
Here's the [current offset value](http://www.leapsecond.com/java/gpsclock.htm).
The whole difference is caused by [leap seconds](https://en.wikipedia.org/wiki/Leap_second).
While the rate rotates at approximately 86400 SI seconds per day, it is actually slightly slower (86400.001, for example).
Due to this, the TAI time advances faster and occasionally a *leap second* must be added to the UTC timestamp to keep the difference to TAI under 0.9 seconds.

While this shouldn't influence you if all your computer use a recent `linuxptp` version, with some sensors, you might need to set a constant offset manually in your `phc2sys` command with the `-O` flag. 

# Debugging
#### Active time modification
A good way to debug that the time synchronization works is to change the time on the Master device and watch how the client devices react.
Before starting, make sure your device is unplugged from the internet so no internet-based time synchronization can take place while we do our tests.
On your Master computer, open a terminal window with two panes. In one of the panes, run 
```shell
watch -n 0.1 date +"%T.%6N"
```
This will monitor the current system time in nanoseconds. Keep the other pane open for now.

If your other device is a client computer, open three panes in a new terminal window. Use them to launch:
```shell
sudo journalctl -u phc2sys.service  -e -f
sudo journalctl -u ptp4l.service  -e -f
watch -n 0.1 date +"%T.%6N"
```
While the first two commands watch our two services in a `live` mode, the last one again reports the system time in nanoseconds.
Now, in the unused master computer pane, set the current time to a value that's slightly offset from `now()`, for example, one hour off:
```shell
# modify the date to be no more than 1 hour off the current system time
sudo date --set="2024-11-14 15:50:00.000"
```
and observe what's going on on the other computer.

To sync the time back after connecting to the internet, use `sudo systemctl restart ntpsec`.

Similarly, one can debug any sensors with ROS drivers by running
```shell
ros2 topic echo <topic_name> --field=header.stamp
```
and verifying that the stamp time change follows the computer's clock.

#### Wireshark
Use Wireshark to check if there's any PTP communication at all on your interface. In the filter config, `ip.addr == <your_source_ip> && ptp` to specify the device. You should see packets coming from both devices.