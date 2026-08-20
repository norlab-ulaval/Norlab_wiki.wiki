## Internal IMU
The integrated IMU in the Anymal-D is a Epson M-G365PD: [Datasheet](https://www.epsondevice.com/sensing/en/pdf/m-g365pdc1_pdf1_briefsheet_e_rev20230630.pdf)

## Depth Cameras

The anymal is equipped with 4x [Realsense Depth Module D430](https://www.intel.com/content/www/us/en/products/sku/98320/intel-realsense-depth-module-d430/specifications.html) (OEM model with no color sensor). 

## Wide Angle Cameras

The front and back wide angle cameras appear to be Flir/Teledyne Blackfly S, model [BFS-PGE-16S2C-CS](https://www.teledynevisionsolutions.com/products/blackfly-s-gige/?model=BFS-PGE-16S2C-CS&vertical=machine%20vision&segment=iis). 

Connection: GigE Vision, each camera sits on its own isolated PoE-capable subnet (enp4s0 192.168.20.1/24 for front, enp5s0 192.168.30.1/24 for rear), MTU 9000 (jumbo frames) with rx/tx ring buffers bumped via udev.

Resolution: 1440×1080, equidistant (fisheye) distortion model

## Payload Connectors

The connectors are as follows:
- J1 - JST Sales America Inc., B05B-PASS-1-TFT(LF)(SN)
- J3 - Molex, 430450421
- J6 - Amphenol ICC (FCI), 98424-G52-10LF
- J7 - JST Sales America Inc., BM06B-PASS-TFT(LF)(SN)
- J10 - Amphenol ICC (FCI), 98424-G52-12LF

Here is the info we have on the pinouts:

<img height="200" alt="105200_J3_PWR" src="https://github.com/user-attachments/assets/924d7079-2b54-4bc3-b00f-255da092a959" />
<img height="200" alt="105200_J7_RS485" src="https://github.com/user-attachments/assets/f8c34461-58e5-4f7b-945e-d2e1dfb039a8" />
<img height="200" alt="105200_J10_USB2" src="https://github.com/user-attachments/assets/27098ba4-4e1e-4792-b439-62a04f11ce6c" />