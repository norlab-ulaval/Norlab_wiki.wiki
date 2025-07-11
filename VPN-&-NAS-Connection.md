There's a detailed description for other OS than Linux [here](https://www.ulaval.ca/technologies-de-linformation/connexion-au-reseau-de-luniversite) and [AnyConnect](https://vpncampus1.ulaval.ca/+CSCOE+/portal.html).

## 1. Install `openconnect`
```
sudo apt install openconnect
```
## 2. Connect to ulaval vpn
```
sudo openconnect vpn2.ulaval.ca -u <IDUL>@ulaval.ca
```
## 3. Confirm the connection on your Microsoft Authentificator phone application
Make sure you have enabled notification authentication. 
Go to [Microsoft Sign-In](https://mysignins.microsoft.com/security-info) and make sure you have `Microsoft Authentificator - notification` turned on and not `Microsoft Authentificator - hardware token`.

![image](https://github.com/user-attachments/assets/eb12f506-9120-4ab5-99f9-f6592b5d6b88)

## 4. Connect to the NAS of your choice: [bucheron](https://nas-bucheron.norlab.ulaval.ca/), [yeti](https://nas-yeti.norlab.ulaval.ca/) or [bigfoot](https://nas-bigfoot.norlab.ulaval.ca/) using your assigned credentials.