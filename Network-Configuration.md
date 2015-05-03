# Basic Network Configuration

We have found that using a topology and IP configuration similar to that shown below works reliably:
![Networking_Example](https://github.com/OpenPTrack/open_ptrack/blob/master/docs/images/OPT_Networking_Example.jpg?raw=true)

**Note: In our typical setups, the SwissRanger is on a second network interface (NIC) card, allowing it to be on a separate segment** (This is done to conserve bandwidth on the OPT LAN, and is particularly important for high-bandwidth devices like the Point Grey GigE cameras.)