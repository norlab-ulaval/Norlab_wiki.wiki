<h2>Introduction</h2>

This post is here in case anyone ever has to deal with setting up CUDA, which can easily become a massive pain. Following these steps, you should be able to set up a working environment with CUDA in only a few minutes.

<h2>First off</h2>

I recommend using GPU driver **nvidia-driver-510** (not the server driver). To do this, open Additional Drivers in your Ubuntu apps. If you can't select the driver, run the following command, reboot, and try again afterwards:

`sudo ubuntu-drivers install`

<h2 id="with-anaconda">With PyTorch</h2>

Installing CUDA alongside PyTorch is pretty simple. Go to [this website](https://pytorch.org/get-started/locally/), select your preferences and run the command. Everything should be automatically set up and good to go.

<h2 id="without-anaconda">Without PyTorch</h2>

Installing CUDA without PyTorch is a tiny bit more complicated. Go to [this website](https://developer.nvidia.com/cuda-toolkit-archive), select the CUDA version you want, select your preferences and run the runfile commands, this last part being the simplest option. When running the installer, unselect installing the driver. Leave everything else as is, and select Install.