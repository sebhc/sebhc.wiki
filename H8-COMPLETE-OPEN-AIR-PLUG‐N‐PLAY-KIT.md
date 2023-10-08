Les Bird's H8 COMPLETE OPEN AIR PLUG-N-PLAY KIT<br>
lesbird65@gmail.com

### DESCRIPTION
The H8 COMPLETE OPEN AIR Plug-n-Play Kit contains all boards needed for a fully operational H8 computer. The kit consists of the following items:
* H8-FP FRONT PANEL
* H8-BP BACKPLANE WITH 10 SLOTS
* H8-Z80-ORG0-64K CPU BOARD (assembled and ready to go)
* H8-17 DISK CONTROLLER BOARD (assembled and ready to go) WITH HSFE (HARD SECTOR FLOPPY EMULATOR)
* H8-4 MULTI-SERIAL PORT BOARD (assembled and ready to go) WITH TWO DB9 ADAPTERS
* TWO 3.5" FLOPPY DRIVES
* USB SERIAL PORT CABLE
* BOOTABLE DISK WITH H8DIMGR4 ON 3.5" MEDIA

Just plug in the boards, hook up the cables and go!

#### WHAT YOU NEED
Although the kit includes everything to get you up and running you'll still need a few additional items

* ATX POWER SUPPLY. I recommend this one:
[MICRO ATX POWER SUPPLY](https://www.amazon.com/APEVIA-SFX-AP400W-Solution-Micro-Supply/dp/B01MEDG1PM)
* PC H19 EMULATOR for [PC](https://github.com/sebhc/sebhc/blob/master/wiki/H19/H19EMU3-x64.zip) / [Mac](https://github.com/sebhc/sebhc/blob/master/wiki/H19/H19EMU3-OSX.zip) to communicate with the H8
* You most likely will want a 2nd USB-to-Serial port adapter so you can plug it into port 340Q to use with H8DIMGR. This will allow you to create disks from the large library of disk images. I recommend this one which is also the same one that comes with the kit: [USB-to-RS232](https://www.amazon.com/Adapter-Chipset%EF%BC%8CDB9-Serial-Converter-Windows/dp/B0759HSLP1)<br>

### INSTALL STEPS
The H8-2023 COMPLETE OPEN AIR PLUG-N-PLAY KIT is expanded from the H8-Z80 PLUG-N-PLAY KIT. Follow the steps for the H8-Z80 PLUG-N-PLAY KIT to install the cards and to make a backup of the floppy disk.<br>
[H8 Z80 INSTALL STEPS](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUG-N-PLAY-INSTALL)<br>

With the open air kit I found it easier to install the cards with the backplane on a flat surface:<br>
![CARD INSTALL](https://github.com/sebhc/sebhc/blob/master/wiki/H8-OPEN-AIR-PnP/IMG_3235.jpg)<br>

Once cards are plugged in roll the backplane so the cards are upright then plug in the front panel. As shown on the Z80 INSTALL page don't forget to plug in the 5 pin ribbon cable from the back of the front panel (5 pin connector) to the Z80 card (5 pin connector):<br>
![FRONT PANEL PLUGGED IN](https://github.com/sebhc/sebhc/blob/master/wiki/H8-OPEN-AIR-PnP/IMG_3236.JPG)<br>

### H8-FP FRONT PANEL
BOARD LAYOUT<br>
![H8-FP LAYOUT](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/H8-FP-LAYOUT.png)<br>

XRAY VIEW<br>
![H8-FP XRAY](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/H8-FP-XRAY.png)<br>

### H8-BP BACKPLANE WITH 10 USABLE SLOTS
BOARD LAYOUT<br>
![H8-BP LAYOUT](https://github.com/sebhc/sebhc/blob/master/wiki/H8BP/H8-BP-LAYOUT.png)<br>

XRAY VIEW<br>
![H8-BP XRAY](https://github.com/sebhc/sebhc/blob/master/wiki/H8BP/H8-BP-XRAY.png)<br>

### H8-Z80-ORG0-64K
BOARD LAYOUT<br>
![H8-Z80-ORG0-64K LAYOUT](https://github.com/sebhc/sebhc/raw/master/wiki/H8-Z80-2023/H8-Z80-ORG0-64K-V1.0R5.png)<br>

XRAY VIEW<br>
![H8-Z80-ORG0-64K XRAY](https://github.com/sebhc/sebhc/raw/master/wiki/H8-Z80-2023/H8-Z80-ORG0-64K-V1.0R5-XRAY.png)<br>

GERBERS [ZIP](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-2023/H8-Z80-GERBERS.zip)

Includes:
* XCON8 ROM
* ROM SOCKET FOR PAM37 EXPANSION
* 64k SRAM ONBOARD
* ORG0 SO CAN BOOT CP/M
* PRECONFIGURED AND READY TO GO

### H8-17
BOARD LAYOUT<br>
![H8-17-V2 LAYOUT](https://github.com/sebhc/sebhc/raw/master/wiki/H8-17/H8-17-V2.0R2.png)<br>

XRAY VIEW<br>
![H8-17-V2 XRAY](https://github.com/sebhc/sebhc/raw/master/wiki/H8-17/H8-17-V2.0R2-XRAY.png)<br>

GERBERS [ZIP](https://github.com/sebhc/sebhc/blob/master/wiki/H8-17/H8-17-V20-GERBERS-V13.zip)

#### HSFE
HSFE (Hard Sector Floppy Emulator) - emulates hard sector pulses so the H8 and H8-17 controller thinks it is reading and writing to a hard sector disk. This allows the H8 to use 3.5" disk drives and 3.5" floppy disk media.<br>
![HSFE1](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/HSFE1.png)<br>

#### 3.5 FLOPPY DRIVES
![FLOPPY DISK DRIVES](https://github.com/sebhc/sebhc/blob/master/wiki/H8-OPEN-AIR-PnP/FLOPPYDRIVES.jpg)<br>

### H8-4
BOARD LAYOUT<br>
![H8-4 LAYOUT](https://github.com/sebhc/sebhc/raw/master/wiki/H8-4/H8-4-V2.2R1.png)<br>

XRAY VIEW<br>
![H8-4 XRAY](https://github.com/sebhc/sebhc/raw/master/wiki/H8-4/H8-4-V2.2R1-XRAY.png)<br>

GERBERS [ZIP](https://github.com/sebhc/sebhc/blob/master/wiki/H8-4/H8-4-GERBERS-V23.zip)

#### DB9 ADAPTER

Adapter standalone view<br>
![H8-4-DB9](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/H8-4-DB9.png)<br>

Adapter installed on H8-4<br>
![H8-4-DB9 INSTALLED](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/H8-4-DB9-2.png)<br>

GERBERS [ZIP](https://github.com/sebhc/sebhc/blob/master/wiki/H8-4/H8-4-DB9-GERBERS-V12.zip)

#### COMPLETE KIT
![FRONT POWERED UP](https://github.com/sebhc/sebhc/blob/master/wiki/H8-OPEN-AIR-PnP/IMG_3221.JPG)<br>

![FRONT OVERVIEW](https://github.com/sebhc/sebhc/blob/master/wiki/H8-OPEN-AIR-PnP/IMG_3241.JPG)<br>

![SIDE VIEW](https://github.com/sebhc/sebhc/blob/master/wiki/H8-OPEN-AIR-PnP/IMG_3244.JPG)<br>

![FRONT PANEL ANGLED](https://github.com/sebhc/sebhc/blob/master/wiki/H8-OPEN-AIR-PnP/IMG_3247.JPG)<br>
