This is a first draft explaining the Doodle Labs antennas' setup for ASAP-MO. We have 3 antennas: 2 mini-OEM Dual-Band Mesh Rider Radio - 915 MHz and 2450 MHz (ISM bands) [datasheet here](https://techlibrary.doodlelabs.com/mini-oem-dual-band-mesh-rider-radio-915-mhz-and-2450-mhz-ism-bands) and 1 Multiband Wearable Mesh Rider Radio – 915 MHz and 2450 MHz (ISM bands) [datasheet here](https://techlibrary.doodlelabs.com/nano-oem-dual-band-mesh-rider-radio-915-mhz-and-2450-mhz-ism-bands-1).

```
Wearable Antenna
MAC: 00-30-1A-3A-67-EA
IP: 10.223.103.234
Hardware: Sturdy Steve
Hardware IP: 10.223.50.200 / Subnet: 255.255.0.0
```
```
Clearbox Antenna
MAC: 00-30-1A-3A-4F-9A
IP: 10.223.79.154
Hardware: XXX
Hardware IP: 10.223.50.XXX / Subnet: 255.255.0.0
```
```
Beigebox Antenna
MAC: 00-30-1A-3A-10-C2
IP: 10.223.16.194
Hardware: Castor
Hardware IP: 10.223.50.4 / Subnet: 255.255.0.0
```

To teleoperate using Sturdy Steve, start the script in `norlab_robot`
```
./asapmo_remote_control.sh
```