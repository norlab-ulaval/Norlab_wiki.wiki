# CAN bus

## Peak-CAN driver on Linux

[Source](http://www.peak-system.com/fileadmin/media/linux/index.htm)

```console
tar -xzf peak-linux-driver-8.16.0.tar.gz
cd peak-linux-driver-8.16.0/
sudo apt install libpopt-dev
make clean
make
sudo make install
sudo modprobe pcan
cat /proc/pcan
```
