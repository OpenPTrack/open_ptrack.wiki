# nVidia Jetson TX1 Installation Guide

OpenPTrack is currently being ported and tested to work on the [Jetson TX1](http://www.nvidia.com/object/jetson-tx1-module.html). As the TK1 has an ARM processor, the installation process and libraries deviate from the Master branch installation process.

## Flashing the TK1

1. Download the nVidia Jetpack [here](https://developer.nvidia.com/embedded/dlc/jetpack-l4t-2_0). A login will be required to download this file. Creating an account is free.

2. Now, in terminal windows navigate to where the Jetpack file was downloaded and run:

      `chmod +x JetPack*`

Then,

      `./JetPack...run`

3.  [This](http://developer.download.nvidia.com/embedded/L4T/r23_Release_v1.0/NVIDIA_Jetson_TX1_Developer_Kit_User_Guide.pdf) guide can be used to flash the TX1. When configuring the Jetpack installion for the TX1, it should look like this:

![](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/tx1_jetpack_install.jpg?raw=true)

4. After the Jetpack installation is complete, SSH into the TX1 from another machine:

     ssh -XC ubuntu@tegra-ubuntu

The default password is `ubuntu` if requested.