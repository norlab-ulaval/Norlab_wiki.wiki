For Lora connection we use this [dongle](https://www.amazon.ca/Waveshare-Transfer-Acquisition-Agriculture-TCXO-Oscillator/dp/B0C23QP97G/ref=asc_df_B0C23QP97G/?tag=googleshopc0c-20&linkCode=df0&hvadid=706738331967&hvpos=&hvnetw=g&hvrand=12074483241027863285&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9000264&hvtargid=pla-2235541650899&psc=1&mcid=8f7caf6b0677310d98745523dcac808a&gad_source=1).

```
sudo apt install dkms
cd ~/repos/
git clone https://github.com/rogerjames99/spi-ch341-usb.git
cd spi-ch341-usb
ls /dev
stty -echo raw speed 115200 < /dev/ttyACM1 && cat /dev/ttyACM1
```

# Steps to setup raspberry pi:
1. Wait for cloud-init to finish (around 2 minutes)
2. Fail for password login so:
```
sudo reboot
```
2.  Login with `user:` robot, `password:` macaroni
3. Optionnal: Setup keyboard layout -> Canada International: sudo dpkg-reconfigure keyboard-configuration
# Fix ethernet connection
4. Modify netplan network config: 
```
sudo vim /etc/netplan/50-cloud-init.yaml
```
The file must have the following content:
```
network:
    version: 2
    renderer: networkd
    ethernets:
        eth0:
            dhcp4: false
```
5. Try the new network configuration: 
```
sudo netplan try
```
6. Apply the modifications made to the network config file: 
```
sudo netplan apply
```
7. Execute the updates:
```
sudo apt update
sudo apt upgrade
sudo apt install network-manager
```
8. Reboot:
```
sudo reboot
```



