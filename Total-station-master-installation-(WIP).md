For Lora connection we use this [dongle](https://www.amazon.ca/Waveshare-Transfer-Acquisition-Agriculture-TCXO-Oscillator/dp/B0C23QP97G/ref=asc_df_B0C23QP97G/?tag=googleshopc0c-20&linkCode=df0&hvadid=706738331967&hvpos=&hvnetw=g&hvrand=12074483241027863285&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9000264&hvtargid=pla-2235541650899&psc=1&mcid=8f7caf6b0677310d98745523dcac808a&gad_source=1).

```
sudo apt install dkms
cd ~/repos/
git clone https://github.com/rogerjames99/spi-ch341-usb.git
cd spi-ch341-usb
ls /dev
stty -echo raw speed 115200 < /dev/ttyACM1 && cat /dev/ttyACM1
```