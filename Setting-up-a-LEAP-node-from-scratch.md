# Flashing the SD card with the LEAP Node software

Locate the `sdcard.img` file from the shared Google Drive. Download it and follow the instructions below to flash the SD card with the image.

In all cases you will need an SD Card adapter for your PC so that you can connect the .

## Flashing on Windows

On Windows you will need to use a flashing tool, since it does not include a system utility like `dd` on Linux and macOS that can be used for this process. It is recommended to use [Balena Etcher](https://etcher.balena.io/), although other applications might also work.

Once you have installed the application, select the SD card image file (`sdcard.img`) and then connect the SD Card to your computer and select the target drive on the application. Then click on flash. Once the process is complete, you can extract the SD Card. Try to eject the SD card safely to ensure the data is not corrupted.

## Flashing on Linux

- Connect the SD Card to the computer. Locate the target block device `/dev/*` using:

```sh
$ sudo fdisk -l
Disk /dev/sdb: 14.65 GiB, 15728640000 bytes, 30720000 sectors
Disk model: USB3.0 CRW   -SD
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x00000000

Device     Boot Start     End Sectors  Size Id Type
/dev/sdb1  *        1   65536   65536   32M  c W95 FAT32 (LBA)
/dev/sdb2       65537 1089536 1024000  500M 83 Linux
```

- Locate a drive that has the size of your SD card and make sure that it is the right drive.
- Unmount any filesystems of the drive and its partitions with `umount`. In the example above, you will need `sudo umount /dev/sdb1` and `sudo umount /dev/sdb2`.
- Flash the `sdcard.img` to the disk using `dd`: `sudo dd bs=1M if=./sdcard.img of=/dev/sdb status=progress`. Make sure to replace your output drive by the actual drive that corresponds to your SD Card.
- Eject the SD Card using `sudo eject /dev/sdb`.

# First boot

- Insert the SD Card into the Raspberry Pi computer, and plug in the power cable to the Raspberry Pi. 
- Once it has booted, it will create a WiFi hotspot called `LEAP-Setup`. 
- Connect to it from your computer/tablet/phone using the `Tech4Equality` password. 
- Once connected, navigate to `http://leap.local` using a web browser.
- After the introduction page, you will reach the storage configuration page. 
- Once you reach this page, connect the storage USB drive to the Raspberry Pi.
- Refresh the storage devices and select the right device. 
- Follow the rest of the instruction prompts until the device is fully configured.

After configuration the device will be available at `http://t4eq.local`. A status page will show diagnostics information at `http://leap.local/status`. 