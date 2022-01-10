### Add any interesting information about the Warthog that could help others students!
---

# Computer:
* The computer model is AIV-Q170V1FL ([website link](https://www.landitec.com/products/in-vehicle-computer/aiv-q170v1fl-detail/))

# Camera:
* Model: Dalsa Genie Nanon C1920 ([website link](https://www.teledynedalsa.com/en/products/imaging/cameras/genie-nano-1gige/)
* To tranfer the images from the camera to the Warthog computer, the ethernet card called **enp4s0** on linux _(need to verify if it is the complete name, but is the port LAN4 of the computer)_ now take Jumbo Packets. Regular ethernet connection supports 1500 bytes packet, but by enabling Jumbo Packets, we can send packets as large as 9000 bytes. It allows the camera to increase its number of Frame Per Second (FPS). The command to change the size of the packet is done in the ***rc.local*** each time the computer boots.

