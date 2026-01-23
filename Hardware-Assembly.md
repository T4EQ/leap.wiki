The initial prototype of the hardware includes a [4.2inch e-ink display module from WaveShare](https://www.waveshare.com/4.2inch-e-paper-module.htm). This is to simplify the hostname and IP address discovery of the board for development. This display module is not planned to be included in other units.

The full assembly can be seen in the following image:

<p align="center">
    <img alt="Hardware assembly" src="https://github.com/user-attachments/assets/c34cd0c8-1ebf-4c51-a72e-49d90ca93d21" width="800" >
</p>

## Assembly steps:

- Connect the external USB SSD with the provided USB A to micro USB B cable. Use one of the blue ports in the Raspberry pi to ensure best performance (since both the drive and the blue ports support USB 3.0, at up to 5 gbps).
- Connect the display as indicated [below](#display-assembly) to the 40-pin header of the Raspberry Pi.
- Plug the micro SD card in the micro SD slot on the bottom of the Raspberry Pi.
- Connect an Ethernet cable from the Router to the Raspberry Pi.
- Finally, connect the Raspberry Pi power supply to the USB C port of the Raspberry Pi.

## Display assembly

The display connection requires a bit more care, since the right cables need to be connected to the right pins of the Raspberry Pi 40-pin header. 

### Display pinout

The display includes a number of pins labeled: 
- `VCC`, which provides 3.3 V power to the display.
- `GND`, for the ground reference of the display. 
- `DIN`, corresponding to the SPI line known as MOSI or SDI.
- `CLK`, corresponding to the clock line of an SPI interface.
- `CS`, corresponding to the chip select line of the SPI peripheral.
- `DC`, a custom digital line used to select between data or command mode.
- `RST`, a reset pin for the display.
- `BUSY`, a busy indicator pin.

### Raspberry Pi 40-pin header pinout

The Raspberry Pi 40-pin header offers the following pinout:

<p align="center">
<img width="900" alt="Raspberry Pi 40-pin header pinout" src="https://github.com/user-attachments/assets/f07eb8db-3da3-48ad-a653-bc007667ed17" />
</p>

The numbers inside each pin indicate the `Pin number`. They should not be confused with the `GPIO number` (of the BMC SoC) indicated in each pin description. This guide uses `Pin numbers` to describe the connection between display and the Raspberry Pi.

### Interconnection between the display module and the Raspberry Pi 40-pin header

| e-Paper  | 40-pin header pin number |
|----------|--------------------------|
| VCC      | 1                        |
| GND      | 5                        |
| DIN      | 19                       |
| CLK      | 23                       |
| CS       | 24                       |
| DC       | 22                       |
| RST      | 11                       |
| BUSY     | 18                       |

The following pictures can be used to double-check the connections:

<p align="center">
<img src="https://github.com/user-attachments/assets/9eb43880-c2b9-4e3a-8bfb-2b1646fece51" width="800">
<img src="https://github.com/user-attachments/assets/73f868ed-6512-4604-969c-223773cbeedc" width="800> 
</p>

# Initial boot

During the initial boot after assembly, the Raspberry Pi should refresh the display (which is obvious by the alternating black and white colors on it) and display the new IP address and hostname.

You may then connect to the VDS over SSH with `ssh t4eq@vds.local` or, in case you don't have mDNS setup on your host computer `ssh t4eq@<IP ADDRESS>` using the IP address shown in the display.

At this time the *default password* is configured to *t4eq*.

## Configuring WiFi

Unless required, it is recommended to use Ethernet connectivity when possible. To configure WiFi you will need first an Ethernet connection to a network with DHCP. Once the Raspberry Pi has configured the ethernet interface, you can SSH into it and run `sudo raspi-config`. Enter the menu `System Options` and then `Wireless LAN` and configure the SSID and password of the network.

