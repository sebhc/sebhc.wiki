Turn your H8 into a [RomWBW](https://github.com/wwarthen/RomWBW) CP/M computer
* 16MHz
* Up to 115,200 baud
* 512K ROM
* 512K BANKED RAM (Z2 MMU)
* IDE INTERFACE (PPIDE 82C55)
* Software selectable speed control (2MHZ, 4MHZ, 8MHZ or 16MHZ)
* RS232 with 16C550 UART built-in

[BOM](https://github.com/sebhc/sebhc/wiki/H8-Z80-ROMWBW-V1.0#bom) and misc [PARTS](https://github.com/sebhc/sebhc/wiki/H8-Z80-ROMWBW-V1.0#parts)

**AUTOEXEC FOR CP/M**<br>
RomWBW implements an AUTOEXEC batch file which is called PROFILE.SUB. If you want to auto execute commands when booting to a RomWBW supported CP/M OS you will need to create a file called <b>PROFILE.SUB</b> and add your commands to it.

#### PARTS
[4GB Compact Flash](https://www.aliexpress.us/item/2255799922748202.html) for $4.30/ea from AliExpress<br>
[DB9 Ribbon Cable](https://www.amazon.com/Antrader-Serial-Bracket-Motherboard-Adapter/dp/B07FZZ34RD) 6 for $10 from Amazon<br>
[DB9 Gender Changer](https://www.amazon.com/abcGoodefg-DB9-Changer-Coupler-Adapter/dp/B087BFYZ8L?th=1) 10 for $11.50 from Amazon<br>
[CF TO IDE Adapter](https://www.aliexpress.us/item/2251832737632935.html) $1.99/ea from AliExpress. Solder single header into pin 20 for power<br>
[CF TO IDE Adapter](https://www.amazon.com/SinLoon-Adapter-Memory-Card-Reader/dp/B07Y2MSLC9) on Amazon for $9<br>
[RIGHT ANGLE FEMALE CONNECTORS](https://www.amazon.com/Right-Female-Header-2-54mm-Connector/dp/B00R1M3JRQ?th=1) 10 for $10 on Amazon - cut down to 25 pins for the PCB edge connectors<br>
[2x40 HEADERS](https://www.amazon.com/Uxcell-Double-Straight-Header-Strip/dp/B00X77A472) 5 for $7 on Amazon<br>
[1x40 HEADERS](https://www.amazon.com/2-54mm-Single-Female-Header-Connector/dp/B08Y8RTKXG) 40 for $9 on Amazon - cut to 2 and 3 pins as needed<br>
[2x20 FEMALE HEADER](https://www.amazon.com/uxcell-2-54mm-40-Pin-Female-Connector/dp/B00R1LLM1M) 10 for $8 on Amazon - for the IDE connector soldered on back of CPU board<br>

Also see the [BOM](https://github.com/sebhc/sebhc/wiki/H8-Z80-ROMWBW-V1.0#bom) below

**H8 2MHZ FRONT PANEL ADAPTER**<br>
Along with your RomWBW CPU board you should have also received a 2MHZ front panel adapter. This adapter will allow your H8 front panel to work at speeds higher then 2MHZ. See this page for more: https://github.com/sebhc/sebhc/wiki/H8-FP-2MHz-ADAPTER

**SOFTWARE**<br>
[Win32DiskImager](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/win32diskimager-1.0.0-install.exe) for writing disk images to a CF card (local copy)

H8 Z80 ROMWBW CPU card runs pretty much all of the standard CP/M software:<br>
[Humongous CP/M software archive](http://cpmarchives.classiccmp.org/)<br>

[SETSPD.ZIP](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/SETSPD.zip) software speed set program for Heath RomWBW boards that have software selectable speed control (V1.0R6+ and RS232 V1.0R2+)<br>
[SPEEDTST.ZIP](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/SPEEDTST.zip) a simple speed tester. Counts up a 32bit integer until 256 ticks (512ms) have elapsed and then displays the results (20MHZ=2FxxxH, 16MHZ=27xxxH, 8MHZ=13xxxH, 4MHZ=9xxxH, 2MHZ=4xxxH)<br>

[PIE 1.5 FULL SCREEN EDITOR](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/PIE-16.zip) for the H19/H89<br>
[H19 GAMES](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/GAMES.zip) for RomWBW<br>

[C80 V3.1](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/C80V31.zip) for CP/M with long/float libraries<br>

#### V3.5 ROM AND CF IMAGES
NOTE: The V3.5 ROM requires a matching version of the compact flash disk image. If you were using V3.2.1 previously and want to boot your H8 with V3.5 then you will need to use a new RomWBW V3.5 compact flash disk image.

[RomWBW V3.5 ROM image](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/HEATH_std-3.5.zip) at 9600 baud<br>
[RomWBW V3.5 CF disk image](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/hd1k_msxcombo.zip) V3.5 with CP/M 2.2, ZSDOS 1.1 and CP/M 3 and all MSX ROMs. Write this image to a compact flash card using Win32DiskImager (linked above) and boot to any of the OSes on it<br>

#### V3.2.1 ROM AND CF IMAGES (deprecated in favor of V3.5)
[RomWBW ROM images](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/HEATH_ROMWBW_IMAGES.zip) includes all V3.2.1 ROM images for the Heathkit H8 (FP, FP9600). See included TXT file for details<br>
[RomWBW CF disk image](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/hd1k_combo.zip) V3.2.1 write this image to a compact flash card and boot to any of the OSes on it<br>

[RomWBW HEATH_FP](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/hbios_rom_heathfp.lst) memory layout text file

### THE H8 FRONT PANEL
![front panel](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/export_0.GIF)<br>
Due to the way RomWBW works along with the constant memory paging the H8 front panel works a bit differently then it does with the standard Heath flavor Z80 CPU board. The new front panel is always active so you can switch to view different CPU registers at any time, just press a key to view a register (see below). There are 2 memory paging locations when running RomWBW. There's the application memory location and there's the interrupt memory location. When the front panel is being serviced the active memory location is the interrupt page. When you view a memory location you are viewing the contents of the application memory page. At any time you can switch to the CPU speed register (press 7 on the keypad) and use the +/- keys to increase/decrease the CPU speed.

```
Front panel keys:
0 - no action
1 - view the SP (stack pointer) register
2 - view the AF register pair
3 - view the BC register pair
4 - view the DE register pair
5 - view the HL register pair
6 - view the PC (program counter) register
7 - view the CPU speed register (use +/- to increase/decrease the CPU speed)
8 - v3.2.1 - no action / v3.5 - show clock timer since power up
9 - v3.2.1 - enter debug mode (keep pressing to cycle through modes) / v3.5 - no action
+ - next register pair or increase CPU speed
- - prev regsiter pair or decrease CPU speed
* - toggle front panel display
/ - no action
. - view a memory location (use keypad to enter a memory location in split-octal)
```

<b>SOFTWARE SPEED CONTROL</b>
The RS232 version of the RomWBW board includes software speed control. What this means is you can adjust the speed of the CPU via software or by using the H8 front panel. The speed can be switched on-the-fly between 2, 4, 8 and 16MHZ. Use the SETSPD utility to change the speed via the command line.

Sometimes it is necessary to force the board to a certain speed when running applications. Here's an example of how to switch the speed down to 8MHZ in an application and then restoring it back to the original speed upon exit:

```

SPDLOC  EQU     0FFECH  ; SHADOW VALUE STORED HERE
SPDADR  EQU     30H     ; PORT FOR THE SPEED CONTROL HARDWARE
.
* SOMEWHERE AT THE BEGINNING OF THE APPLICATION
        CALL    SETSPD
.
.
.
EXIT    EQU     $
        CALL    RSTSPD
* EXIT TO CP/M
.
.
SETSPD	EQU	$
	LDA	SPDLOC  ; LOAD THE SHADOW VALUE (FRONT PANEL USES THIS)
	STA	SPDVAL  ; SAVE IT
	MVI	A,1     ; 0=16MHZ, 1=8MHZ, 2=4MHZ, 3=2MHZ
SETSPD1 EQU	$
	STA	SPDLOC  ; UPDATE SHADOW VALUE WITH NEW SPEED
	OUT	SPDADR  ; OUTPUT TO THE PORT
	RET
RSTSPD	EQU	$
	LDA	SPDVAL  ; LOAD SAVED VALUE
	JMP	SETSPD1 ; ..AND RESTORE IT
*
SPDVAL  DB      0       ; STORE SAVED VALUE HERE

```

### MANUALS
[RomWBW User Guide](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/MANUALS/RomWBW%20User%20Guide.pdf)<br>
[RomWBW ROM Applications Guide](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/MANUALS/RomWBW%20ROM%20Applications.pdf)<br>
[RomWBW OS Applications Guide](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/MANUALS/RomWBW%20Applications.pdf)<br>
[RomWBW System Guide](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/MANUALS/RomWBW%20System%20Guide.pdf)<br>

### UCSD P-System
Write one of the following images to a CF card then boot by typing "2" and pressing enter at the boot loader prompt<br>
[UCSD P-System](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/psys.zip) Wayne Warthen's original VT100 version<br>
[UCSD P-System 2](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/psys2.zip) removed VT100 hack from the PSYS BIOS<br>
[UCSD P-System H19](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/psysh19.zip) configured to run on H19 terminal by Glenn F. Roberts<br>
[UCSD P-System Manual PDF](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/MANUALS/UCSD%20p-System%20Users%20Manual.pdf)<br>

### SCHEMATICS
[512K RAM ROM](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/512kROMRAM.pdf) from the RC2014 schematic<br>
[IDE INTERFACE](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/RC2014-IDE-8255.pdf) from the RC2014 IDE schematic<br>

### PCB
![H8-Z80-ROMWBW-V10R3](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/H8-Z80-ROMWBW-V10R1.png)

<b>RS232 VERSION</b><br>
![ROMWBW RS232](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/H8-Z80-ROMWBW-IDE-RS232-V10R3-JUMPERS.png)

[GERBERS RS232 V1.0R4 (ZIP)](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/H8-Z80-ROMWBW-RS232-V10R4-GERBERS.zip)<br>

#### BOM
```
CHIPS

3x  74LS540
1x  74LS14
1x  74LS640
1x  74LS148
1x  75188
1x  75189
1x  16C550
2x  74LS32
1x  74LS00
2x  74LS138
1x  74HCT138
1x  74LS139
2x  74LS74
2x  74LS670
1x  74HCT04
1x  74LS393
1x  74HCT4052
1x  TL7705
1x  Z80 (20MHZ)
1x  AS6C4008 (512K RAM)
1x  39SF040 (512K ROM)
1x  82C55
1x  1.8432MHZ OSC DIP8 (HALF CAN)
1x  16.384MHZ OSC DIP14 (FULL CAN)
2x  7805 5V REGULATOR
1x  78L12 12V REGULATOR
1x  79L12 -12V REGULATOR

PASSIVES

18x  1K 1/4w resistor
 4x  4.7K 1/4w resistor (1K also works in place of 4.7K)
 4x  10K 1/4w resistor
 7x  470ohm 1/4w resistor
 3x  330ohm 1/4w resistor
 1x  1K bussed resistor array (9 pin)
27x  0.1UF capacitor (filter caps)
 4x  2.2UF 50V electrolytic capacitor
 1x  RED LED 5mm
 1x  YELLOW LED 5mm
 2x  BLUE LED 5mm
 6x  GREEN LED 5mm
 3x  1N4149 DIODE
```

Also see the [PARTS](https://github.com/sebhc/sebhc/wiki/H8-Z80-ROMWBW-V1.0#parts) list above

<hr>

RS232 VERSION FRONT VIEW ASSEMBLED<br>
![ROMWBW RS232 FRONT](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/ROMWBW-RS232-FRONT-ASSEMBLED.jpg)<br>

RS232 VERSION REAR VIEW ASSEMBLED<br>
![ROMWBW REAR VIEW](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/ROMWBW-RS232-REAR-CFCARD.jpg)<br>

RS232 VERSION INSTALLED<br>
![ROMWBW INSTALLED](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/ROMWBW-RS232-INSTALLED.jpg)<br>

<b>CLOCK LEDS on RS232 VERSION</b><br>

```
 ON +  ON = 16MHZ
 ON + OFF =  8MHZ
OFF +  ON =  4MHZ
OFF + OFF =  2MHZ
```

### COMPACT FLASH CONFIGURATION
First you should read the [RomWBW User Guide](https://github.com/wwarthen/RomWBW/blob/master/Doc/RomWBW%20User%20Guide.pdf) which will explain everything I'm about to tell you.<br>
<br>
The CF card should be recognized as disk #2 as shown below:<br>
![DISK CONFIG](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/ROMWBW-SCN-1.png)<br>
The CF card has a CP/M partition and a FAT32 partition. When connected to your PC you may be prompted to format the unrecognized partition, don't do that. You can copy files to and from the FAT32 partition from your PC and then access them when you boot CP/M.

I recommend booting into ZSDOS as shown below. Slice 1 on disk #2 has ZSDOS:<br>
![ZSDOS](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/ROMWBW-SCN-2.png)<br>
There are other operating systems on other slices. Slice 0, for example, has CP/M 2.2 and slice 2 has the NZCOM OS.

Access the FAT32 partition from ZSDOS as shown below:<br>
![FAT32 CPM](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/ROMWBW-SCN-3.png)<br>

### HRUN
On the CF card in the FAT32 partition should be a folder called HRUN which is the HDOS emulator that runs under CP/M. Copy the files to USER 5 as shown below:<br>
![FAT COPY](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/ROMWBW-SCN-4.png)<br>

Also on the CF card are all the HUG software disks that I had in my collection. These are in the HUG folder on the FAT32 partition. You can copy HDOS files to the USER 5 folder and run them using the HRUN HDOS emulator as shown below:<br>
![HRUN1](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/ROMWBW-SCN-5.png)<br>

Here I copied SPACEWAR.ABS from HUG disk 885-1029 to the CP/M computer so I can run it in the HDOS emulator:<br>
![HRUN2](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/ROMWBW-SCN-6.png)<br>

### QUICKLY COPYING FILES TO/FROM PC
To quickly copy files to and from your PC use Xmodem. At 115,200 baud the transfer is usually pretty quick.<br>
To send a file to the PC use "XM S FILENAME.EXT":<br>
![XM-1](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/XM-S-PACMAN83.png)<br>

Then in your terminal program choose the option to receive a file via Xmodem. In my H19 emulator you can press F12 to pull up the menu then press 'R' to receive an Xmodem file:<br>
![XM-2](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/XM-S-PACMAN83-2.png)<br>

In my H19 terminal you'll be prompted to enter a file name when the transfer is done. Type it in and hit ENTER and the file will be saved to your desktop.<br>
![XM-3](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/XM-S-PACMAN83-3.png)<br>

The same process can be used to transfer from PC to CP/M by using "XM R FILENAME.EXT" and then in my emulator press F12 and 'S' to send a file via Xmodem<br>

If you have several files to send to the CP/M computer zip them up on the PC then send the zipped file to the CP/M computer via Xmodem. When done you can unzip the file on the CP/M computer by typing "UNZIP FILENAME /E". The '/E' option tells unzip to extract the files.

