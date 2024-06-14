# Add any interesting information about the Husky that could help others students !

# Motion platform

## Motors

The Husky utilizes [MMP S22-346F-24V GP52-079](https://midwestmotion.com/products/brgp/24v/50-59rpm/200-265inlb/MMP%20S22-346F-24V%20GP52-079.pdf) motors with the following parameters :

![Husky Motor](https://raw.githubusercontent.com/norlab-ulaval/Norlab_wiki/main/robots/husky/husky-motors.png)

## Encoders

The motors are sharing a shaft with [these encoders](https://midwestmotion.com/encoders.html).
These encoders have the reference [US Digital E2-1024-375-IE-D-G-B](https://www.usdigital.com/products/encoders/incremental/kit/e2/?q=E2-1024-375-IE-D-G-B)

## Drivers

The Husky is equipped two [MDL-BDC24](https://www.digikey.ca/en/products/detail/texas-instruments/MDL-BDC24/2184732) motor drivers in a controller / device configuration. Communication between both drivers is done through a CAN bus (120 ohm resistors are plugged on each side), while communication with the main onboard computer is done through a serial port.

# Mechanical Details 

* `Baseline: 0.55 m`
* `Wheel radius: 0.165 m`

# Software

## Computer

Powered by [Dell optiplex 3070 i7](https://www.pcliquidations.com/p143635-dell-optiplex-3070-micro?&gad_source=1&gclid=CjwKCAjw1K-zBhBIEiwAWeCOFw1kVj7JV-TT4eYnA2a6WGt8xvBf4rz1_fMHfZDJ_sYQCK-RYPWSRRoC20QQAvD_BwE).

