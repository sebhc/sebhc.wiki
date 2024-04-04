## NABU COMPUTER PAGE
<hr>

[RomWBW Option Card](https://github.com/sebhc/sebhc/wiki/NABU#nabu-romwbw-option-card) to turn your NABU into a standalone PC<br>

<hr>

![NABU IN BOX](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/IMG_2422.jpg)
![OPENED](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/IMG_2449.jpg)
![UP AND RUNNING](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/IMG_2455.jpg)<br>
<br>
We will use this page to track any interesting NABU creations and to help port some of the NABU games to HA8-3 and vice versa.
#### OFFICIAL NABU HOME PAGE
[NABU HOME](https://nabu.ca)<br>
#### NABU TECHNICAL SPECS
<b>Z80 CPU</b> @ 3.58MHZ<br>
<b>4K ROM</b> @ 0000H - 0FFFH<br>
<b>64K DRAM</b> 8 CHIPS (64K x 1)<br>
<b>TMS9918 GRAPHICS</b> WITH 16K DRAM AT:<br>
DATA TRANSFER @ 0xA0H<br>
LATCH ADDRESS @ 0xA1H<br>
<b>AY3-8910 AUDIO</b> AT:<br>
I/O PORT A @ 0x40H (WRITE DATA)<br>
I/O PORT B @ 0x40H (READ DATA)<br>
INT ENABLE @ 0x41H (LATCH ADDRESS)<br>
<b>4 EXPANSION SLOTS</b> AT:<br>
SLOT 1 @ PORT 0xC0 - 0xCF (INT 4)<br>
SLOT 2 @ PORT 0xD0 - 0xDF (INT 5)<br>
SLOT 3 @ PORT 0xE0 - 0xEF (INT 6)<br>
SLOT 4 @ PORT 0xF0 - 0xFF (INT 7)<br>
<br>
[UNOFFICIAL NABU HOW-TO (PDF)](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/howto.pdf)<br>
[TECHNICAL MANUAL (PDF)](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/Nabu_Computer_Technical_Manual_by_MJP-compressed.pdf)<br>
[TECHNICAL SPECS (PDF)](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/Nabu_PC_Technical_Specifications.pdf)<br>
#### SERVER ISSUES ON LINUX
From vtgearhead on [Discord](https://discord.com/channels/1051285909292716112/1099848015298183318/1108451698034360340) "A word of warning for others who may be running somewhat back-level Linux systems.  Ubuntu 18.04 shipped with a version 4.x.x mono runtime.  Although this might appear to work, the "official" NABU server does not operate properly and nothing will load.  After updating to 6.12.0.182 things are copacetic.  Seems like a runtime level check would be a good addition to the server." and also "The mono based server includes a CP/M build that can be served locally. If running on a case-sensitive filesystem (e.g. Linux) the file 'cpm22.sys' must be renamed to uppercase 'CPM22.SYS'".

<hr>

#### NABU ROMWBW OPTION CARD
Forget floppies and Cloud CP/M - just boot directly to CP/M, ZSDOS, CP/M 3 and more from compact flash<br>
<br>
![ROMWBW OPTION CARD](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU-ROMWBW-OPTION-BOARD-V10R3.png)<br>
[V10R3 GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU-ROMWBW-OPTION-V10R3-GERBERS.zip) option card - run a 40 pin IDE ribbon cable from the Option Card to the adapter<br>
[40 PIN ADAPTER GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU-ROMWBW-ADAPTER-V10R2-GERBERS.zip) 40 pin ribbon cable to Z80 DIP - 
this plugs into the Z80 socket and connects to the Option Card via a standard 40 pin IDE ribbon cable<br>

* 512K RAM
* 512K ROM [IMAGE FOR SST39SF040 AND F18A](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU_STD.zip)
* IDE INTERFACE (COMPACT FLASH BOOT) [COMPACT FLASH IMAGE WITH ALL OS'S](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/hd1k_combo.zip)
* 16550 BASED RS232 PORT
* SOFTWARE SPEED CONTROL
* BOOT CP/M 2.2, CP/M 3, ZSDOS, NZ-COM, ZPM3 DIRECTLY FROM COMPACT FLASH
* BOOT CP/M 2.2, ZSDOS, BASIC, FORTH DIRECTLY FROM ROM
* COPY FILES TO/FROM FAT PARTITION ON COMPACT FLASH

Option Card Adapter - plugs into Z80 socket on the NABU motherboard<br>
![OPTION CARD ADAPTER](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU-ROMWBW-ADAPTER.jpg)<br>

Option Card - plugs into any of the NABU Option Card slots<br>
![OPTION CARD](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU-ROMWBW-OPTION-CARD.jpg)<br>

<hr>

#### NABU HOMEBREW DEVELOPMENT
NABU DEV requires the nightly build of Z88DK. Below is a link to the nightly from May 2, 2023<br>
[Z88DK TOOLSET FOR NABU DEV](http://nightly.z88dk.org/z88dk-win32-20230502-28111c7c3-20898.zip)<br>
<br>
To compile a C program for NABU from the command line:<br>
```
zcc +nabu -vn --list -m -create-app -compiler=sdcc main.c -o "C:\NABU Segments\000001.nabu"
```
You must create the output folder, in this example "C:\NABU Segments", as the compiler will not create it for you<br>
#### CABLE WIRING
DTECH RS-422 USB ADAPTER - [AMAZON](https://www.amazon.com/Serial-Converter-Adapter-Supports-Windows/dp/B076WVFXN8)<br>
MIDI CABLE - [AMAZON](https://www.amazon.com/Mellbree-Compatible-Keyboard-Sampler-External/dp/B093SX3R9T)<br>
<br>
![MIDI CABLE WIRES](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/IMG_2444.jpg)<br>
5 PIN MIDI PLUG - PLUG SIDE VIEW<br>
![5 PIN PLUG SIDE VIEW](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/MIDI-male-plug.png)<br>
<br>
RS-422 TO 5 PIN WIRING DIAGRAM USING DTECH DB9 BREAKOUT<br>
![RS-422-TO-5PIN-DIN](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/RS422-TO-5PIN-COLORED.png)<br>
![MIDI CABLE DB9](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/IMG_2447.jpg)
![MIDI CABLE DB9 WIRED](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/IMG_2448.jpg)
