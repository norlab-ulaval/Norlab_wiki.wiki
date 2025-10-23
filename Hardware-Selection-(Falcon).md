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

Considering **high payload** requirements and **robustness** to failures, the selected airframe is an **Octa-Quad (X8)** configuration, which consists of having eight motors on four axes, for redundancy. With this setup, the drone can still fly in the case of a motor or ESC failure and return home safely. 

<img width="350" alt="504786466-6009916c-ecbd-448c-80aa-c3b146b71e03" src="https://github.com/user-attachments/assets/e9c0ba51-2890-47d5-97fe-415c4386167f" />

In order to build fast and minimize iterations, it was preferred to buy a frame kit instead of trying to DIY something that will break. Unfortunately, there are not that many options in this regard, and especially if you add the requirement to support eight motors. In the end, the [Holybro X650](https://holybro.com/collections/multicopter-kit/products/x650-kits) frame kit was selected, with the intention to customize the motor mounts to fit two motors on each arm. 

<img width="1000" alt="holybro_x650" src="https://github.com/user-attachments/assets/9c9f5b9d-8bcd-43af-b532-d891e11071dd" />

> Note: Although the foldable arms seem like a good idea at first glance, it seems like it unscrews during flight, which can be a serious concern for long flights. I would not recommend it for a future build.


## Motors and Propellers

The following summarizes general recommendations gathered from various online sources regarding the selection of motors and propellers for a custom multirotor UAV.

#### Motor Mount Compatibility
- Motors must match the frame’s mounting pattern.  
- **Supported bolt spacing:** 16–25 mm.

#### Testing and Efficiency Considerations
- Choosing an efficient motor–propeller combination is difficult without a **thrust test bench**.  
- Focus on motors and propellers with **available thrust curves or performance data**.
- Choose brushless motors with **low internal resistance**, **good thermal dissipation**, **high-quality bearings and materials**
- Use the **largest compatible bi-blade propellers** for improved efficiency.  

#### Thrust-to-Weight Ratio
- Each motor should provide **at least 50% more thrust** than its share of the drone’s total weight.  
  - **Estimated drone weight:** 5–8 kg total.  
  - **Required thrust per motor:** 0.5-1 kg.

#### Propeller Size vs. Motor KV
| **Motor Type** | **Recommended Propeller Type** | **Performance Characteristics** |
|----------------|--------------------------------|--------------------------------|
| **Low KV** | Large diameter propellers | Higher efficiency and lift; better for endurance and payload. |
| **High KV** | Small, lightweight propellers | Suited for higher-speed or racing configurations. |

#### Environmental Resistance
- Most brushless motors feature **enamel-coated windings**, providing protection against moisture.  
- Safe to operate in **light rain** or **occasional water exposure**.

The final choice was the [MAD Components 4008 IPE (380KV)](https://mad-motor.com/products/4008-ipe-brushless-motor?VariantsId=11006) with  [16.2x5.3 Inch FLUXER Pro Glossy Carbon fiber folding propeller](https://www.mad-motor.com/products/fluxer-carbon-fiber-folding-propeller-162x53-inch?VariantsId=10165). This gives a propulsion efficiency of more than 80% at half-throttle, and a thrust-to-weight ratio of more than 2 to handle strong wind and disturbances. 

<img width="300" alt="image" src="https://github.com/user-attachments/assets/dfa4f97e-dabd-450a-833e-513594db6c34" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/74629ca6-4e2a-4c2c-920c-fcdccc03a169" />
<img width="600" alt="image" src="https://github.com/user-attachments/assets/abbee64f-5920-4e39-a9c8-1322996f5976" />


## Electronic Speed Controllers

ESCs are chosen based on the following criterion:
* Needs to be suitable for the selected motors and batteries
* Should ideally fit inside the drone's arms (inside diameter: 18 mm)
* Firmware should support bidirectional DSHOT for telemetry feedback

The selected ESCs are the ones that also come with the extended kit by Holybro, [Tekko32 F4 45A](https://holybro.com/products/tekko32-f4-45a-esc). It comes with the recent AM32 firmware, which is suitable for telemetry readings. 

<img width="300" alt="image" src="https://github.com/user-attachments/assets/b565badb-8cd3-474e-98ea-0c2b6ab864a2" />

> Note: I had some issues with the ESCs at first, as they would not spin fast enough for the drone to takeoff. See [[Encountered Issues|Encountered Issues (Falcon)]] for the details of how to modify the parameters. 

