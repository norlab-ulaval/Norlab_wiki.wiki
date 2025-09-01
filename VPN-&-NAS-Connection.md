There's a detailed description for other OS than Linux [here](https://www.ulaval.ca/technologies-de-linformation/connexion-au-reseau-de-luniversite) and [AnyConnect](https://vpncampus1.ulaval.ca/+CSCOE+/portal.html).

---
## Add the VPN to Linux Interface
### 1. Installation
```
sudo apt install network-manager-openconnect
sudo apt install network-manager-openconnect-gnome
```
### 2. Go to Settings -> Network and add VPN
Select the first option:

<img src="https://github.com/user-attachments/assets/2d257082-2a73-4bf7-aba9-70745e06afef" alt="VPN Connection" width="600" />

### 3. Add the VPN Protocol and Gateway:
<img src="https://github.com/user-attachments/assets/b63e5e91-72dd-474b-a628-eb7860be679b" alt="ULaval Connection" height="500" />

### 4. Now you should see the VPN in your Linux Interface:
<img src="https://github.com/user-attachments/assets/f3034a14-0952-4f44-977a-f150faa4ac12" alt="VPN Interface" height="300" />

### 5. Connect to the NAS of your choice: [bucheron](https://nas-bucheron.norlab.ulaval.ca/), [yeti](https://nas-yeti.norlab.ulaval.ca/) or [bigfoot](https://nas-bigfoot.norlab.ulaval.ca/) using your assigned credentials.

---

## Mount any NAS on your computer
In Files, go to Other Locations and use `sftp://nas-<NAS>.norlab.ulaval.ca/` with the NAS of your choice:

<img src="https://github.com/user-attachments/assets/9c034b33-9daf-4e89-b61a-621058bfd340" alt="VPN Interface" width="1500" />

<!--# Connect using OpenConnect-->
<!--## 1. Install `openconnect`-->
<!--```-->
<!--sudo apt install openconnect-->
<!--```-->
<!--## 2. Connect to ulaval vpn-->
<!--```-->
<!--sudo openconnect vpn2.ulaval.ca -u <IDUL>@ulaval.ca-->
<!--```-->
<!--## 3. Confirm the connection on your Microsoft Authentificator phone application-->

---

## Troubleshooting
Confirm the connection on your Microsoft Authentificator phone application, make sure you have enabled notification authentication. 
Go to [Microsoft Sign-In](https://mysignins.microsoft.com/security-info) and make sure you have `Microsoft Authentificator - notification` turned on and not `Microsoft Authentificator - hardware token`.

![image](https://github.com/user-attachments/assets/eb12f506-9120-4ab5-99f9-f6592b5d6b88)