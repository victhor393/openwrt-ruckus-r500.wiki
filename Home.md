Introduction
============

This is a port of OpenWrt 19.07 for the Ruckus Wireless R500 enterprise wireless access point.

It's currently here in case someone else finds it useful, it cannot be merged upstream, as it's somewhat unfinished at the time of writing. However, it's very functional and most hardware features (including the wireless radios) work, so it should be somewhat usable. In fact, I use it as my AP every day...

Hardware details
================

* SoC: Qualcomm Atheros QCA9557 720MHz MIPS 74Kc
* RAM: 256MB
* Flash: 64MB SPI NOR
* 2.4GHz radio: integrated QCA9557
* 5GHz radio: QCA9882
* Switch: QCA8337
* Infineon SLB9645 TPM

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
4. NC (blank)
5. RXD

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

