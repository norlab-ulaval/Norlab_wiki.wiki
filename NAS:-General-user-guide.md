This guide describes the general guidelines for the usage of Synology NAS in Norlab.
We have four NASes. To access any of them, you must be connected to ULaval's network or have a direct link between the NAS and your computer. The four NASes are:

1. [Bucheron](http://132.203.26.203:5000/#/signin):Dataset graveyard; not organized. [DS418](https://global.download.synology.com/download/Document/Hardware/DataSheet/DiskStation/18-year/DS418/enu/Synology_DS418_Data_Sheet_enu.pdf)
2. [Yeti](https://nas-yeti.norlab.ulaval.ca:5001/#/signin): Norlab's album; not organized. [DS1618+](https://global.download.synology.com/download/Document/Hardware/DataSheet/DiskStation/18-year/DS1618+/enu/Synology_DS1618_Plus_Data_Sheet_enu.pdf)
3. [Bigfoot](https://nas-bigfoot.norlab.ulaval.ca:5001/): Actively maintained; datasets; organized; hosts LDAP server. [DS1821+](https://global.download.synology.com/download/Document/Hardware/DataSheet/DiskStation/21-year/DS1821%2B/enu/Synology_DS1821%2B_Data_Sheet_enu.pdf)
4. [Sasquatch](http://192.168.3.70:5000/): Actively maintained; robot backups; is located in the workshop. [DS923+](https://global.download.synology.com/download/Document/Hardware/DataSheet/DiskStation/23-year/DS923%2B/enu/Synology_DS923%2B_Data_Sheet_enu.pdf)

Sasquatch is currently not connected to ULaval's network.

## Accessing the NAS
All devices share the same user and group space. What this means is that you need a single account to access any of them. The account information is maintained on Bigfood through LDAP.
To create a new account, contact one of the NAS admins (Matěj, Veronica, or someone else with access to Norlab's 1Password). The admin information is stored there. The admin will need some credentials to create your account:
- ULaval IDUL
- ULaval email address
Once the account is created, you will receive an email with the password. Use any of the links above to open the NAS in your browser.

All users have a 2TB personal storage on the Bigfoot NAS. After logging in, open File Station and navigate to /home:
<img width="1026" height="422" alt="image" src="https://github.com/user-attachments/assets/54269ecd-6a47-4f6d-8200-b1f103a6030d" />

All other files and directories are read-only by default. If you need specific access somewhere, ask your admin.

## Mounting USB devices
It might be sometimes faster to plug in your external SSD and copy the files to the NAS that way. All NASes are equipped with one or more USB ports. After plugging in the USB, your device should appear in the File Station. If it doesn't, you will need to ask your admin for help.

External devices are managed in the NAS' Control Panel. Open the Control Panel and navigate to **External Devices**. The admin should see the device there. Go to settings and verify that under LDAP groups, all users have Read/Write access to the device:
<img width="1087" height="737" alt="image" src="https://github.com/user-attachments/assets/de69104c-21fb-45c3-8388-e8e3c966bfcb" />
Unfortunately, this default behaviour doesn't always work so you might need to change the permissions for each connected device individually. To do this, open the Control Panel again and navigate to **Shared Folder**.  You should see your USB device there. Click on it and click on Edit. Then modify the permissions the same way as you did before:
<img width="1969" height="737" alt="image" src="https://github.com/user-attachments/assets/3119bdf0-2da1-4ba1-9a01-9b09fcd02ba3" />

Now unmount and plug the device back in. All users should see it now.

## Managing LDAP users and groups
The users and groups for all four NASes are managed from one place: the Bigfoot NAS. This is possible through [LDAP](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol). Bigfoot is the LDAP server, and any device can use it as a client. The management is done in the **LDAP Server** app on Bigfoot. You can easily add new users or groups here, or assign users to groups:
<img width="391" height="226" alt="image" src="https://github.com/user-attachments/assets/dd7aebc8-0bd9-427e-9e45-3965bd739630" />

The other NASes don't need any special apps; everything is done inside the Control Panel. Open it and navigate to **Domain/LDAP**. Here, you can set up a new connection or verify that the client is synchronized. Normally, clients sync with the server every 60 minutes.

The password used for the clients to the LDAP server is stored in Norlab's 1Password.

<img width="677" height="339" alt="image" src="https://github.com/user-attachments/assets/5ba8a0c1-d445-45d2-9ba2-f9df16dda231" />


### Changing permissions
Permissions are managed in two places: the Control Panel for Shared Folders and File Station for general directories/files inside a Shared Folder. When modifying the permissions start writing the user's username/group and it will appear:
<img width="1573" height="941" alt="image" src="https://github.com/user-attachments/assets/b13b4b3d-9b81-4321-ba65-2071587708b2" />

## UPS

UPS (uninterruptible power supply) is a big battery box located under the NAS desk. It serves as an emergency power source when the power outlet voltage drops. In that case, it sends a signal to the Bigfoot NAS, which informs the other NASes, and they all shut down after 5 minutes.

### Basic information:
- **Model**: APV Back-UPS Pro 1300G/1500G
- **Installation date**: January 4th 2026
- **Battery replacement**: 2030
- **User guide and warranty location**: Office supplies cabinet
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/5f051ff6-6c80-485d-92a0-c5dc9486fcad" />

