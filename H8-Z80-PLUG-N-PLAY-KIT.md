### DESCRIPTION
The H8 Z80 Plug-n-Play Kit contains all boards needed for a fully operational H8 computer. The kit consists of the following items:
* H8-Z80-ORG0-64K CPU BOARD (assembled and ready to go)
* H8-17 DISK CONTROLLER BOARD (assembled and ready to go) WITH HSFE (HARD SECTOR FLOPPY EMULATOR)
* H8-4 MULTI-SERIAL PORT BOARD (assembled and ready to go) WITH TWO DB9 ADAPTERS
* TWO 3.5" USB FLOPPY DRIVES WITH IDC ADAPTER
* USB SERIAL PORT CABLE
* ATX POWER SUPPLY JUMPER BRIDGE
* BOOTABLE DISK WITH H8DIMGR4 ON 3.5" MEDIA

Just plug in the boards, hook up the cables and go!

#### WHAT YOU NEED
Although the kit includes everything to get you up and running you'll still need a few additional items

* HEATHKIT H8 COMPUTER CASE AND FRONT PANEL
* ATX POWER SUPPLY for powering the HSFE and the floppy drives. I recommend this one which is small and, if you ever convert your H8 to use an ATX power supply, this one will fit nicely in the back of the H8 chassis.
[MICRO ATX POWER SUPPLY](https://www.amazon.com/APEVIA-SFX-AP400W-Solution-Micro-Supply/dp/B01MEDG1PM)
* PC/Mac and H19 EMULATOR for [PC](https://github.com/sebhc/sebhc/blob/master/wiki/H19/H19EMU3-x64.zip) / [Mac](https://github.com/sebhc/sebhc/blob/master/wiki/H19/H19EMU3-OSX.zip) to communicate with the H8
* You most likely will want a 2nd USB-to-Serial port adapter so you can plug it into port 340Q to use with H8DIMGR. This will allow you to create disks from the large library of disk images. I recommend this one which is also the same one that comes with the kit: [USB-to-RS232](https://www.amazon.com/Adapter-Chipset%EF%BC%8CDB9-Serial-Converter-Windows/dp/B0759HSLP1)<br>

### INSTALLATION STEPS
Just got your H8-Z80 Plug-n-Play Kit? Follow [these](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUG-N-PLAY-INSTALL) steps to install it.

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

#### 3.5 USB FLOPPY DRIVE WITH 34 PIN IDC ADAPTER

Why spend $70+ for a used 3.5" floppy drive? Now you can use a $15 USB 3.5" floppy drive with your Heathkit computer.<br>
26 pin flex cable to 34 pin IDC adapter<br>
![26to34-1](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/26TO34-ADAPTER1.png) 
![26to34-2](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/26TO34-ADAPTER2.png) 
![26to34-3](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/26TO34-ADAPTER3.png) 
![26to34-4](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/26TO34-ADAPTER4.png)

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

### COMPLETE KIT
![Complete Kit](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/IMG_2684.jpg)<br>
![HSFE and cables](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/IMG_2689.jpg)<br>
![H8-4 with USB serial cable](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/IMG_2690.jpg)<br>
