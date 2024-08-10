Multipurpose Z80 CPU board
* [RomWBW MODE](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUS-PLUS-2024#romwbw-configuration)
* [H8 Z80 MODE](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUS-PLUS-2024#h8-z80-configuration)
* 82C55 IDE port
* 16550 COM port set to 350Q
* 512K RAM/ROM
* Software speed control (2 to 16MHZ)
* ORG0
* JUMPER selectable mode (WBW/H8)
* Boot HDOS 2 and 3 and Heath CP/M from compact flash

### HDOS BOOT FROM CF CARD
* Switch the board to H8 mode using the jumpers
* Burn a ROM with the 8K Heath Z80 ROM image from below
* Install the ROM on the Z80 board
* Burn a compact flash with one of the images from below
* Install it on the back of the Z80++ board
* After H8 reset or power up press 3 on the keypad
* You should see "0-CF 1-HF" on the front panel<br>
![CFsmall](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/CF-small.jpg)<br>
* Press 0 on the keypad to boot from the onboard CF card
* You should see "Ld0-06" on the front panel<br>
![LDsmall](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/LD-small.jpg)<br>
* Press the number for the partition to boot and then press the # key on the keypad
* Partitions are 0=HDOS 3, 1=HDOS 2, 2-6=CPM 2.2.04

### ROM IMAGES
Switching modes requires that the ROM be swapped out. For RomWBW it must be burned to a SST39SF040 and for H8 Z80 mode it must be burned to a SST39SF010/020 or 040.

RomWBW ROM images [512K IMAGES](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/HEATH_ROMWBW_IMAGES.zip)<br>
* HEATH_FP.rom is set up for 115,200 baud
* HEATH_FP9600.rom is set up for 9,600 baud

Heath Z80 ROM images [8K IMAGE](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/H8-Z80PLUSPLUS-HCF-xcon8.zip)<br>
* XCON8 with 1 button CF boot on an 8K ROM image (Rick Davis Jr. and Joe Travis)

### COMPACT FLASH DISK IMAGES (Rick Davis Jr. and Joe Travis)
These are the same images. One requires HDDRawCopy and the other requires Win32DiskImager in order to write them to a compact flash<br>

[HCF for Z80++](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/H8-Z80PLUSPLUS-Distribution.imgc) - use [HDDRawCopy (EXE download)](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/HDDRawCopy1.20Setup.exe) to copy to compact flash card<br>
[HCF for Z80++](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/H8-Z80PLUSPLUS-HCFIMAGE.zip) - use [Win32DiskImager (EXE download)](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/win32diskimager-1.0.0-install.exe) to copy to compact flash<br>

[GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/H8-Z80-PLUS-PLUS-V10R1.zip) for 1.0R1<br>

```
CHIPS

4x  74LS540
1x  74LS14
1x  74LS640
1x  74LS148
1x  75188
1x  75189
2x  74LS04
1x  74HCT04
4x  74LS30
2x  74LS00
4x  74LS74
3x  74LS32
2x  74LS138
1x  74HCT138
1x  74LS139
1x  74LS541
2x  74LS670
1x  74LS393
1x  74HCT4052
1x  74LS38
1x  TL7705
2x  7805 5V REGULATOR
1x  78L12 +12V REGULATOR
1x  79L12 -12V REGULATOR
1x  Z80 20MHZ
1x  AS6C4008 512K RAM
1x  39SF040 512K ROM
1x  16C550
1x  82C55
1x  1.8432MHZ OSC DIP8 (HALF CAN)
1x  16.384MHZ OSC DIP14 (FULL CAN)
```

### H8 Z80++ CONFIGURED FOR H8 MODE
![Z80PLUSPLUS-FRONT](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/Z80PLUSPLUS-FRONT.jpg)<br>
### H8 Z80++ REAR VIEW WITH CF ADAPTER
![Z80PLUSPLUS-FRONT](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/Z80PLUSPLUS-REAR.jpg)<br>

# LAYOUT
![LAYOUT](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/H8-Z80-PLUS-PLUS.png)

# RomWBW CONFIGURATION
Boots to the RomWBW command prompt. Requires that a RomWBW ROM be installed<br>

![RomWBW MODE](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/H8-Z80-PLUS-PLUS-ROMWBW.png)

# H8 Z80 CONFIGURATION
Boots HDOS or Heath CP/M on an H17 hard sector disk. Requires that an XCON8 (4k) ROM be installed<br>

![H8 Z80 MODE](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/H8-Z80-PLUS-PLUS-Z80MODE.png)

# XRAY VIEW
![XRAY VIEW](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUS-PLUS-2024/H8-Z80-PLUS-PLUS-XRAY.png)

