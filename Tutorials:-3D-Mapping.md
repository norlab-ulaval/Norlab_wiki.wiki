# Preparation

## Copying the demonstration data

Copy the content of the usb key in a folder named demo/ in your home folder.

## Installing libnabo

> cd ~/
mkdir repos && cd repos/
git clone git://github.com/ethz-asl/libnabo.git
cd libnabo/
mkdir build && cd build/
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo ..
make
sudo make install
