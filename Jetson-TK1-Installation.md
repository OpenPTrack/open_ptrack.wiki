# OpenPTrack Jetson TK1 Installation Guide

OpenPTrack is currently being ported and tested to work on the [Jetson TK1](http://www.nvidia.com/object/jetson-tk1-embedded-dev-kit.html). As the TK1 has an ARM processor, the installation process and libraries deviate from the Master branch.

**Please note that this installation is still in development, and this process may change in the future.**

**N.B: Support for the Jetson TX1 is forthcoming**

## Flashing the TK1

Before starting the OpenPTrack JK1 installation process your device needs to be flashed per the specifications to follow:

**1.** Download the nVidia Jetpack [here](https://github.com/OpenPTrack/open_ptrack/blob/jetson-dev/jetpack/JetPackTK1-1.1-cuda6.5-linux-x64.run)

**2.** In Terminal, navigate to the folder where the JetPackTK1 1.1 package was downloaded to then run:

    chmod +x JetPack*
    ./JetPack...run

**3.** When the installation process starts, select custom