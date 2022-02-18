Introduction
============

This is a port of OpenWrt 19.07 for the Ruckus Wireless R500 enterprise wireless access point.

It's currently here in case someone else finds it useful, it cannot be merged upstream, as it's somewhat unfinished at the time of writing. However, it's very functional and most hardware features (including the wireless radios) work, so it should be somewhat usable. In fact, I use it as my AP every day...

There is a more updated fork available at: https://github.com/dmascord/openwrt/tree/add_ruckus_r500

Hardware details
================

* SoC: Qualcomm Atheros QCA9557 720MHz MIPS 74Kc
* RAM: 256MB
* Flash: 64MB SPI NOR
* 2.4GHz radio: integrated QCA9557
* 5GHz radio: QCA9882
* Switch: QCA8337
* Infineon SLB9645 TPM

Apparently, this device is codenamed "GD45 BLOODHOUND", or so it says on the board...

MTD layout:

```
device nor0 <ar955x-nor0>, # parts = 6
 #: name                        size            offset          mask_flags
 0: u-boot                      0x00100000      0x00000000      0
 1: u-boot-env                  0x00040000      0x00100000      0
 2: Board Data                  0x00080000      0x00140000      0
 3: datafs                      0x00640000      0x001c0000      0
 4: rcks_wlan.main              0x01800000      0x00800000      0
 5: rcks_wlan.bkup              0x01800000      0x02000000      0
```

Serial port pinout:

Pin header H4
1. TXD
2. GND
3. VCC
4. NC (key)
5. RXD

Speed is 115200 baud. 8 data bits, 1 stop bit, no parity.

Pins are at 3.3V logic level. Exercise caution while connecting through these pins, as your USB-serial adapter could power the board through its ESD diodes. This happens if you disconnect the power supply while having a USB-serial adapter connected, and might cause damage to the USB-serial IC.

Switch port map:

0. `eth1` on QCA9557
1. NC
2. NC
3. External port. Unmarked on case.
4. NC
5. External port. Marked "PoE" on case.
6. `eth0` on QCA9557

GPIO pin map (incomplete):

| Pin    | Function        | Direction | Active |
|--------|-----------------|-----------|--------|
| gpio0  | Reset button    | Input     | High   |
| gpio16 | Red "PWR" LED   | Output    | High   |
| gpio17 | Green "DIR" LED | Output    | Low    |
| gpio18 | Green "AIR" LED | Output    | Low    |
| gpio21 | Green "5G" LED  | Output    | Low    |
| gpio22 | Orange "5G" LED | Output    | Low    |

There are 2 74LV164A shift registers on board. These are probably being used as GPIO expanders, but I have not figured out how they are connected yet. These shift registers might be responsible for controlling the other LEDs on the board.

This board has a u-boot with a slightly broken LZMA implementation that won't load images with a dictionary. So you need to generate images without dictionary.

Header specifications (what I know so far):

| Offset | Length | Function             |
|--------|--------|----------------------|
| 0x0    | 0x4    | "RCKS" magic string  |
| 0xA0   | 0x1    | Image offset address |
| 0xC    | 0x4    | Kernel load address  |
| 0x10   | 0x4    | Image size           |
| 0x2C   | 0xF    | Version string       |
| 0x60   | 0x6    | Board model          |
| 0x7A   | 0xF    | Version string       |
| 0x80   | 0x4    | Image load address   |

Data starts at offset `0xA0`.

Installation instructions
=========================

This port has actually been developed and tested on a Xclaim Xi-3 AP, which is basically a "clone" (rebranded version) of the R500, with no USB port, a single LED visible on the outside (though the board does have all LEDs populated) and a different stock firmware.

That is to say, this port _should_ work on the Xi-3 and the R500. It **will not** work on the R510, despite the similarities, as the hardware is very different.

You will need to use the serial port to flash this image, as I have not reverse engineered the image header format fully, only enough to convince the bootloader to load the image.

These instructions will overwrite the "main" image on the AP. This should still keep the stock firmware loaded on the "backup" image.

First, a few preparations:

1. Boot into the backup firmware image by pressing Ctrl-C on your terminal as soon as the bootloader prompts you to do so to stop autoboot. In the u-boot prompt, enter `bootid 2`, then `reset` to restart the board. It will now boot into the backup firmware image.
2. Disable automatic firmware updates on the stock firmware. The stock firmware will attempt to reflash the other image if its MD5 hash doesn't match that of the latest version, so this is necessary to avoid erasing OpenWrt if you boot into the stock firmware.

Then we need to back up our mtd partitions, especially so we don't lose ART by accident (doing so would render your AP pretty much useless). Alternatively, you can just use a SPI programmer to dump the flash. This is optional.

1. Append the initramfs image with the "header.bin" file. This file contains the header necessary for the bootloader to correctly load the image. This can be done by using `cat header.bin openwrt-ath79-generic-ruckus_r500-initramfs-kernel.bin > initramfs-header.bin`
2. Change the size field of the header at offset 0x10 on the resulting file to its total size in bytes.
3. Copy the resulting file to a TFTP server. Note that the device, by default, uses address `10.0.0.1` and expects a server at `10.0.0.5`, and a filename of `0100000A.img`.
4. On the terminal connected to the device, stop the autoboot process and enter `tftpboot 0x88000000`. This command should load the image as described above at address `0x88000000`. We need to change the load address from the default, as the image is rather large. Otherwise, the uncompressed kernel image would, during the decompression process, overwrite the compressed image that we loaded into RAM, which causes the decompression to fail.
5. Enter `bootlcl 0x88000000`. The board should load the image and boot into OpenWrt.
6. Copy all `/dev/mtdblock*` files, first by copying them to a file, and then to another storage device, perhaps by using `scp` or any other file transfer tool. Note that, due to a workaround (more on that later), you will not be able to copy the "main" firmware image.
7. Reboot the board.

Additionally, you can boot an uncompressed initramfs image directly, without adding the header, using the "bootm" command.

Now to the dangerous part - flashing the board.

1. Append the header to the squashfs image (`openwrt-ath79-generic-ruckus_r500-squashfs-sysupgrade.bin`) with the process described on the previous section. Make sure to change the size field as well.
2. Copy the file to your TFTP server, as on the previous section.
3. On the terminal connected to your device, stop the autoboot process, and enter the following commands:
    
    **From now on, there is no turning back. Your board's flash will be erased and OpenWrt will be installed. Make sure you really want to do this before you proceed! Exercise caution while typing these commands, as you can brick your board if you erase u-boot or the ART**
    * `erase nor0,4` - erases the "main" firmware partition on the flash
    * `tftpboot 0x88000000` - loads an image from TFTP into the specified address
    * `cp.b 0x88000000 0x9f800000 0x1800000` - copies the image we loaded into RAM to the "main" firmware partition in flash
4. Once these commands are done, run `bootid 1` to select the "main" firmware image.
5. Run the `reset` command.
6. If everything has been done correctly, you should see the OpenWrt kernel log scrolling past on your terminal.
7. (optional) If your overlay isn't working (symptoms include jffs2 errors in the kernel log, overlay partition mounted as `tmpfs`, and the inability to save settings), run `mtd erase rootfs_data` to erase the overlay partition, then reboot the board. The overlay should work now.
8. Have fun!


Caveats
=======

* There's no way to reflash the stock firmware through TFTP, apparently (flashes successfully, but won't boot due to a kernel panic). Although my failures could be due to trying to load the R500 firmware into the Xi-3, their stock firmwares might not be compatible (I erased the stock firmware by accident and Ruckus doesn't have the Xi-3 images available for download).
* I haven't fully reverse engineered the header format, so it's not possible to flash OpenWrt from the stock firmware at this time, as the Ruckus firmware updater checks if the image's checksum is correct before attempting to apply the update. Fortunately for me, u-boot doesn't check this!
* There is a workaround to get OpenWrt to detect the root partition. See `target/linux/ath79/dts/qca9557_ruckus_r500.dts`. This workaround skips the image's header, so OpenWrt knows where to find the root partition.
* OpenWrt doesn't generate valid images (i.e. with the header present) right now, hence why it has to be manually added.
* The green "PWR", orange and green "2.4G" LEDs don't work. I suspect they are connected to one of the shift registers on the board, but I haven't figured out which pins are driving these shift registers.
* Sysupgrade doesn't work.
* Restoring configuration files doesn't work. As a workaround, you can restore them manually by extracting the archive on the root filesystem.
* Only `eth1` is available on the switch configuration as a CPU interface.
* TPM isn't functional in OpenWrt. I don't know how it's connected to the QCA9557.
* It's not possible to choose which image to boot from OpenWrt, it has to be done through the u-boot prompt.