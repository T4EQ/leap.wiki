While the VDS system does not have many special requirements for hardware, it has been designed to function with low resource computers like a Raspberry Pi.

The intent is not to constraint the number of systems on which the VDS could be deployed, but instead to provide a reference platform that is known to work and perform optimally. Users may decide to use different platforms, but your mileage may vary.

The following hardware has been selected:
- [Raspberry Pi 4 with 1 GiB of DRAM.](https://www.digitec.ch/en/s1/product/raspberry-pi-4-model-b-1gb-sdram-development-boards-kits-42401545)
- [16 GiB Class 10 micro SD card.](https://www.digitec.ch/en/s1/product/intenso-microsd-class-10-16-gb-microsdhc-u1-memory-card-10409491) 
- [256 GiB USB 3.0 external drive.](https://www.digitec.ch/en/s1/product/intenso-premium-edition-026-tb-external-ssd-8396348) 
- [Official Raspberry Pi Power Adapter.](https://www.digitec.ch/en/s1/product/raspberry-pi-official-4-power-adapter-usb-c-white-development-board-accessories-11268329)

The target platform of the VDS is a Raspberry Pi 4 with 1 GiB of DRAM. This platform was chosen because:
- It is widely available and reasonably cheap (particularly so in the 1 GiB variant).
- Has gigabit ethernet, which helps to serve a larger number of local clients.
- Has USB 3.0, which can be used to attach an SSD and obtain reasonable performance to serve video clients (much more than what could be achieved from the MMC.