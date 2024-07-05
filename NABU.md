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

Installing your RomWBW Option Card - [click here](https://github.com/sebhc/sebhc/wiki/NABU#install-steps)

Booting your RomWBW system - [click here](https://github.com/sebhc/sebhc/wiki/NABU#boot-to-cpm)

Boot directly to CP/M, ZSDOS, CP/M 3 and more from compact flash<br>
<br>
What is RomWBW? Find out here: [RomWBW](https://github.com/wwarthen/RomWBW)<br>
<br>
[YouTube link](https://youtu.be/erAbQPN3zK4)<br>
<br>
No modifications to the NABU motherboard needed. Leave the standard NABU ROM in its socket on the motherboard, no need to remove it. You can switch back to standard NABU mode by changing one jumper on the Option Card.<br>

[ROM V3.5.0-DEV40](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU_STD-20240705.zip) - burn this to the SST39SF040 on the Option Card so you can play MSX games. Set the jumpers on the card as shown [here](https://github.com/sebhc/sebhc/wiki/NABU#option-card-jumper-settings)<br>
[CF IMAGE V3.5.0-DEV40](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/hd1k_combo-20240705.zip) - write this to the CF card with [this](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/win32diskimager-1.0.0-install.exe) utility<br>

[CLOUD CP/M Drive A and B](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABUFAT.zip) all zipped up. Copy these to the WBWFAT partition of the compact flash card so you can access the programs from CP/M. To copy the files from FAT to CP/M use the RomWBW FAT utility. <b>First switch to a user area that is empty</b> and then to copy all files from USER 0 of the CLOUDB drive type:

```
FAT COPY 2:CLOUDB\0\*.* A:
```

#### MSX GAMES

See my MSX8 project on Github: [MSX8](https://github.com/lesbird/MSX8) - the goal to make playing as many MSX games as possible on your NABU computer. In its current state there are nearly 380 working games. All of the MSX ROMs are on the FAT partition of the compact flash in a folder named "MSX8ROMS". You copy the ROMs to your CP/M drive like this:

```
FAT COPY 2:MSX8ROMS/GALAG204.ROM A:
```

Make sure the ROM is copied to the same user area as MSX8.COM and MSX-US.ROM then you can launch the games like this:

```
MSX8 GALAG204.ROM
```

Additionally CLOUDB on the compact flash contains MSXROM.COM and a bunch of MSX games that you can play on your RomWBW NABU computer. Just copy over CLOUDB/0/MSXROM.COM and the MSX ROM files and launch them like this:

```
MSXROM GALAGA.IM2
```

You will need to reboot your NABU when you are done playing due to the way MSXROM takes over the Z80 and RAM.

![ARKANOID](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/ARKANOID.jpg) ![ELEVATOR ACTION](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/ELEVATOR.jpg) ![GALAGA](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/GALAGA.jpg)

#### IN-PROGRESS GAMES BY LES BIRD

Some of my games that work with the NABU RomWBW Option Card: [GAMES.ZIP](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU-GAMES-LES.zip)<br>
<br>
<b>NOTE: As of 04/24/2024 I am working on getting these games optimized and to work with the NABU joysticks. For now these games are considered "in-progress". These games run on my 8MHZ Heathkit H8 with Color Graphics Board which uses the same graphics (TMS9918) and sound (AY3-8910) as the NABU.</b>
<br>
<br>
![MINI9](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/9MINI.png) ![MINIA](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/AMINI.png) ![MINIB](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/BMINI.png) ![MINIC](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/CMINI.png)<br>
<br>
Simple joystick test program: [TESTJOY.ZIP](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/TESTJOY.zip)<br>
<br>
<b>RS232 PORT</b><br>
RS232 port will reliably operate at 38,400 baud. Please set your terminal program accordingly. To boot directly to the RS232 port, when waiting at the RomWBW boot loader prompt press the spacebar twice on the RS232 connected device and control will be transferred to it.

#### OPTION CARD JUMPER SETTINGS

![ROMWBW OPTION CARD](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU-ROMWBW-OPTION-CARD-V10R7-JUMPERS.png)

#### OPTION CARD ASSEMBLED

![FULLY ASSEMBLED BOARD](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU-ROMWBW-OPTION-CARD-V10R7-ASSEMBLED.jpg)<br>

[Option Card V1.0R7 Schematic](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/RomWBWOptionCard-V10R7-SchV1.pdf)<br>
<br>
[V10R7 GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU-ROMWBW-OPTION-V10R7-GERBERS.zip) option card - run a 40 pin IDE ribbon cable from the Option Card to the adapter<br>
[40 PIN ADAPTER GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU-ROMWBW-ADAPTER-V10R2-GERBERS.zip) 40 pin ribbon cable to Z80 DIP - 
this plugs into the Z80 socket and connects to the Option Card via a standard 40 pin IDE ribbon cable<br>

* 512K RAM
* 512K ROM [IMAGE FOR SST39SF040](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU_STD-20240705.zip)
* IDE INTERFACE (COMPACT FLASH BOOT) [COMPACT FLASH IMAGE WITH ALL OS'S PREINSTALLED](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/hd1k_combo-20240705.zip)
* 16550 BASED RS232 PORT (38,400 BAUD)
* BOOT CP/M 2.2, CP/M 3, ZSDOS, NZ-COM, ZPM3 DIRECTLY FROM COMPACT FLASH
* BOOT CP/M 2.2, ZSDOS, BASIC, FORTH DIRECTLY FROM ROM
* COPY FILES TO/FROM FAT PARTITION ON COMPACT FLASH

#### PARTS LIST
```
* 74LS138 - DIP 16
* 74LS139 - DIP 16
* 74LS670 - DIP 16 (two of them)
* 74LS148 - DIP 16
* 74LS00  - DIP 14
* 74LS74  - DIP 14
* 74HCT04 - DIP 14
* 74HCT138- DIP 16
* 75188   - DIP 14
* 75189   - DIP 14
* 39SF040 - DIP 32 FLASH ROM 512KB (ROM IMAGE LINKED ABOVE)
* AS6C4008- DIP 32 512KB RAM
* 16C550  - DIP 40 UART
* 82C55   - DIP 40 PPI
* Z8400   - DIP 40 Z80 CPU

* 0.1UF   - FILTER CAP (13)
* 10K     - RESISTOR (3)
* 1K      - RESISTOR (2)
* 1x9 PIN - 1K BUSSED RESISTOR ARRAY

* 1x2 HEADER (2)
* 1x3 HEADER (1)
* 2x5 HEADER (1)
* 2x4 HEADER (1)

* 2x20 FEMALE HEADER (1)
* 2x20 BOX HEADER (1)
* 1x30 PIN R/A HEADER (1)

* RIGHT ANGLE COMPACT FLASH TO IDE ADAPTER (PART# HX-118 OR HX-2118P)
* 2GB COMPACT FLASH (CF IMAGE LINKED ABOVE)

YOU DO NOT NEED A 1.8432MHZ OSCILLATOR FOR THE UART. THE 1.79MHZ UART CLOCK SIGNAL IS BEING PULLED FROM THE NABU BUSS.

FOR THE ADAPTER YOU NEED
* 2x20 BOX HEADER (1)
* 1x20 MACHINED PIN HEADERS (2)
* 40 PIN IDE RIBBON CABLE
```

#### HOW DOES IT WORK?
A complete plug-n-play system for your NABU Personal Computer. NO CHANGES TO THE NABU MOTHERBOARD OR ROM!

No need to bother with floppies or Cloud CP/M.

Boot directly from the included compact flash card. Preinstalled operating systems include ZSDOS, CP/M 2.2, CP/M 3, NZ-COM and ZPM 3.

The RomWBW Option Card is essentially a Z80 single board computer with everything it needs to operate built onto the card. It interfaces with the NABU peripherals through the Z80 CPU socket on the motherboard. You pop out the Z80 CPU on the NABU motherboard and set it aside and plug the cable with adapter into the Z80 CPU socket on the motherboard. By doing this all address lines (A0-A15) and I/O comes directly from the NABU motherboard. NO NEED TO REMOVE OR MODIFY THE NABU ROM! The standard NABU rom is bypassed when the jumper on the Option Card is set to WBW mode. You can move the jumper to NABU mode and your NABU Personal Computer works just like it did before. The jumper on the Option Card control the MREQ signal and reroutes it to either the Option Card or to the NABU motherboard.

<hr>

<b>OPTION CARD PORTS</b>

```
RS232   48H
IDE     60H
```

<hr>

#### BOOT TO CP/M

When you power up your RomWBW NABU computer you will see a boot loader prompt like this:

```

RomWBW HBIOS v3.5.0-dev.40, 2024-05-14

Unit        Device      Type              Capacity/Mode
----------  ----------  ----------------  --------------------
Char 0      UART0:      RS-232            38400,8,N,1
Char 1      TERM0:      Terminal          Video 0,ANSI
Disk 0      MD0:        RAM Disk          256KB,LBA
Disk 1      MD1:        ROM Disk          384KB,LBA
Disk 2      PPIDE0:     CompactFlash      1919MB,LBA
Disk 3      PPIDE1:     Hard Disk         --
Video 0     TMS0:       CRT               Text,80x24
Sound 0     SND0:       AY-3-8910         3+1 CHANNELS

NABU Personal Computer [NABU_STD] Boot Loader

Boot [H=Help]:
```

At the Boot prompt you can boot to any of several operating systems. My favorite is ZSDOS which is on slice 1 of Disk 2 PPIDE0 so you boot to it by typing the following:

```
Boot [H=Help]: 2.1
```

<b>2</b> is the device you are booting from and <b>.1</b> is the slice you want to boot. Slices are as follows:

0 = CP/M 2.2<br>
1 = ZSDOS V1.1<br>
2 = NZCOM V1.2<br>
3 = CP/M 3.0<br>
4 = ZPM 3

You can also boot to Z-SYSTEM, CP/M 2.2, Forth, BASIC and Tasty BASIC directly from ROM without using the compact flash. Type "L" at the Boot prompt to get a list of ROM bootable applications and operating systems. All of these OSes and applications are burned onto the 512K ROM.

```
Boot [H=Help]: L

ROM Applications:

  M: Monitor
  Z: Z-System
  C: CP/M 2.2
  F: Forth
  B: BASIC
  T: Tasty BASIC
  P: Play a Game
  N: Network Boot
  X: XModem Flash Updater
  U: User App
```

#### INSTALL STEPS

[RomWBW](https://github.com/wwarthen/RomWBW/blob/master/Doc/RomWBW%20User%20Guide.pdf) User's Guide in PDF format

If you bought your RomWBW Option Card on eBay when you unpack it there will be a 40 pin DIP with bent pins on the Z80 socket adapter and the F18A. This is in place to protect the pins that will plug into the sockets on the NABU motherboard

![PIN PROTECTOR](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/INSTALL1.jpg)

Remove the dip socket with bent pins to expose the protected pins.

![PIN PROTECTOR REMOVED](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/INSTALL3.JPG)

Line up the pins with the socket on the NABU motherboard and push down to insert. Make sure there are no pins bent when you push the adapter into the Z80 socket.

![LINE UP AND PUSH DOWN](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/INSTALL5.JPG)

<hr>

Option Card Adapter - plugs into Z80 socket on the NABU motherboard<br>
![OPTION CARD ADAPTER](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABU-ROMWBW-ADAPTER.jpg)<br>

Option Card - plugs into any of the NABU Option Card slots<br>
![OPTION CARD 1](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABUROMWBW1.JPG)<br>
<br>
COMPACT FLASH ON BACK OF CARD - Boot directly to CP/M 2.2, CPM 3.0, ZSDOS and more from the compact flash<br>
![OPTION CARD 2](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABUROMWBW2.JPG)<br>
<br>
![OPTION CARD 3](https://github.com/sebhc/sebhc/blob/master/wiki/NABU/NABUROMWBW3.JPG)<br>
<br>

[F18A FPGA](https://github.com/sebhc/sebhc/wiki/F18A-TMS9918-FPGA-EMULATOR) - plug in place of the TMS9918 on the NABU motherboard. This will give you 80 column mode amongst other great features<br>

<b>PARTS</b><br>
[Z80 CPU](https://www.mouser.com/ProductDetail/ZiLOG/Z84C0008PEG?qs=1C6%2FyOstnVvOWPsPt2TcAQ%3D%3D) from Mouser for $10<br>
[40 PIN IDE CABLE](https://www.amazon.com/dp/B07FZXK2D4) from Amazon for $12<br>
[39SF040 ROM](https://www.mouser.com/ProductDetail/Microchip-Technology/SST39SF040-70-4C-PHE?qs=YClUa%252B2dcx1pgizrqJ6nyQ%3D%3D) DIP-32 from Mouser $3.50<br>
[AS6C4008 RAM](https://www.mouser.com/ProductDetail/Alliance-Memory/AS6C4008-55PCN?qs=E5c5%252Bmu3i3%252BMOyro1Tlhzg%3D%3D) DIP-32 from Mouser for $7<br>
[40 PIN IDC BOX HEADER](https://www.amazon.com/Uxcell-a14112600ux0306-2-54mm-40-Pin-Connector/dp/B00VGDUFK0) pack of 25 from Amazon $10<br>
[40 PIN FEMALE HEADER](https://www.amazon.com/dp/B08R8XHVZF) pack of 25 from Amazon for $7<br>
[40 PIN R/A FEMALE CONNECTOR](https://www.amazon.com/dp/B07P1R9CGT) - pack of 20 from Amazon for $10 (cut down to 30 pins)<br>
[CF to IDE](https://www.amazon.com/SinLoon-Adapter-Memory-Card-Reader/dp/B07Y2MSLC9) from Amazon for $9<br>
[82C55](https://www.ebay.com/itm/392523064548) from eBay, 5 for $5<br>
<br>
<b>CHIPS</b><br>
74LS00N - DIP 14<br>
74LS04N - DIP 14<br>
74LS74N - DIP 14<br>
74LS138N DIP 16<br>
74LS139N - DIP 16<br>
74HCT138N - DIP 16<br>
74LS148N - DIP 16<br>
74LS670N x 2 - DIP 16<br>
82C55 - DIP 40<br>
<br>
<b>RS232 (optional)</b><br>
75188 - DIP 14<br>
75189 - DIP 14<br>
16C550 - DIP 40<br>
<br>
<b>PASSIVES</b><br>
2x  1K RESISTOR<br>
3x 10K RESISTOR<br>
1x 9 PIN 1K BUSSED RESISTOR ARRAY<br>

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
