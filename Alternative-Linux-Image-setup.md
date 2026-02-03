The repository in https://github.com/T4EQ/vds-linux contains a buildroot distribution that is configured to create a WiFi access point so that one may connect to it. This makes it easier to perform the initial configuration of the raspberry pi, as you can connect to the network created by the raspberry pi from a computer and use this network to connect to it via ssh and configure it.

The resulting image is located at https://github.com/T4EQ/vds-linux/releases/tag/aid-india-feature-complete-demo. Download `sdcard.img` and use [Balena Etcher](https://etcher.balena.io/) to flash it to the SD card. The boot the raspberry pi with the SD card connected.

Upon boot, a `VDS-Setup` WiFi network will be available. Connect to it from your computer and then use `ssh t4eq@vds.local` to connect to the device. Once inside, use the shell session to configure the connection to an actual WiFi network with internet access. You can use the following commands:

```
$ nmcli dev wifi rescan 
$ nmcli dev wifi # This command should show the available networks. While the scan runs the SSH connection might become a bit unstable. If you get disconnected, try to restart the ssh connection.
$ nmcli dev wifi connect <WIFI-SSID> password <WIFI-PASSWORD> # Run this once the SSID is present in the list of connections.
```

Note that after the last command above, the `VDS-Setup` network will no longer be available. If you introduced the wrong credentials, you will have to re-flash the SD card and repeat the procedure. However, if everything worked, the raspberry pi will connect to the network and then you will be able to ssh into it using `ssh t4eq@vds.local` as well, assuming you are connected to the same network.

Now follow all the steps from https://github.com/T4EQ/vds/wiki/Setup-Linux-Image#ssd-drive-configuration to configure the SSD drive.