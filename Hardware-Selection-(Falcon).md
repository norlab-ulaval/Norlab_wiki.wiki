## Introduction

Falcon's hardware was carefully selected to ensure robust and safe flight. A detailed spreadsheet listing the considered parts is available [here](https://docs.google.com/spreadsheets/d/18DHXf6h90Yzy8qGXZ-OwQqUJ2q2dH6x5QRG-g98TOSs/edit?usp=sharing).

Quicklinks:
* [Frame Selection](#frame-selection)
* [Motors and Propellers](#motors-and-propellers)
* [Electronic Speed Controllers (ESCs)](#electronic-speed-controllers)
* [Flight Controller](#flight-controller)


## Frame Selection

| **Frame Size** | **Advantages** | **Drawbacks** |
|----------------|----------------|----------------|
| **Small (25 cm)** | - Cheap<br>- Aerodynamic<br>- Fast / Agile<br>- Less regulations (if < 250 g) | - Little payload capacity<br>- Space-constrained |
| **Medium (45 cm)** | - Versatile (Agility or payload)<br>- Good price/quality ratio | - Big payloads reduce flight time<br>- Not suitable for pro flight controllers |
| **Large (65 cm)** | - More stable<br>- More payload<br>- More space (sensors and processing)<br>- Suitable for long-duration flights<br>- Good wind resistance | - Less agile<br>- Expensive |

Considering high payload requirements and robustness to failures, the selected airframe is an Octa-Quad (X8) configuration, which consists of having eight motors on four axes, for redundancy. With this setup, the drone can still fly in the case of a motor or ESC failure and return home safely. 

<img width="350" alt="504786466-6009916c-ecbd-448c-80aa-c3b146b71e03" src="https://github.com/user-attachments/assets/e9c0ba51-2890-47d5-97fe-415c4386167f" />

In order to build fast and minimize iterations, it was preferred to buy a frame kit instead of trying to DIY something that will break. Unfortunately, there are not that many options in this regard, and especially if you add the requirement to support eight motors. In the end, the [Holybro X650](https://holybro.com/collections/multicopter-kit/products/x650-kits) frame kit was selected, with the intention to customize the motor mounts to fit two motors on each arm. 

<img width="1000" alt="holybro_x650" src="https://github.com/user-attachments/assets/9c9f5b9d-8bcd-43af-b532-d891e11071dd" />

> Note: Although the foldable arms seem like a good idea at first glance, it seems like it unscrews during flight, which can be a serious concern for long flights. I would not recommend it for a future build.


## Motors and Propellers
