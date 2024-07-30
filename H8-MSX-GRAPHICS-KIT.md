The H8 MSX GRAPHICS KIT is a pair of H8 cards which include a [RomWBW CPU card](https://github.com/sebhc/sebhc/wiki/H8-Z80-ROMWBW-V1.0) and the [H8 MSX GRAPHICS CARD](https://github.com/sebhc/sebhc/wiki/H8%E2%80%90MSX). The kit allows you to play MSX games on your H8 computer. The kit features are as follows:

- RomWBW CPU card running at 16MHz
- IDE interface with compact flash storage (no floppies)
- MSX Graphics Card with support for bluetooth wireless game controllers
- TMS9918 F18A graphics on a Tang Nano 9K FPGA with HDMI output
- AY-3-8910 audio chip with 3.5mm audio jack
- [Front Panel 2MHz Adapter](https://github.com/sebhc/sebhc/wiki/H8-FP-2MHz-ADAPTER)

For a good audio speaker you might consider this one: [Amazon Ball Speaker](https://www.amazon.com/Portable-Mini-Capsule-Speaker-System/dp/B007OYAVLI). It has great sound and is small enough to fit inside the H8 chassis.

Install the cards in your H8 and install the front panel 2MHz adapter (link above).

Playing MSX games is achieved with my [MSX8](https://github.com/lesbird/MSX8#msx8) CP/M program.

On the compact flash is a DOS FAT partition which includes all of the MSX game roms and the MSX8 program. To see and copy files from the FAT partition you use the RomWBW FAT utility like this.

Directory listing (FAT DIR 2:)

![FATDIRECTORY](https://github.com/sebhc/sebhc/blob/master/wiki/H8-MSX-GRAPHICS-KIT/Screenshot%202024-07-30%20070958.png)

Copy files (FAT COPY 2:0MSXROMS/GALAG204.ROM A:)

![FATCOPY](https://github.com/sebhc/sebhc/blob/master/wiki/H8-MSX-GRAPHICS-KIT/Screenshot%202024-07-30%20071041.png)

### PLAYING MSX GAMES

The MSX8 program along with a few game roms should already be copied to your compact flash card. To play the games do the following:

At the RomWBW Boot loader prompt you want to boot to ZSDOS by typing "2.1" (disk device 2, slice #1):

![BOOTLOADER](https://github.com/sebhc/sebhc/blob/master/wiki/H8-MSX-GRAPHICS-KIT/Screenshot%202024-07-30%20065542.png)

When you see the A: prompt you want to switch to user area 5 by typing "A5:":

![USERAREA5](https://github.com/sebhc/sebhc/blob/master/wiki/H8-MSX-GRAPHICS-KIT/Screenshot%202024-07-30%20065647.png)

At the A5: prompt type MSX8 followed by the game you want to play (example: MSX8 GALAG204.ROM):

![LAUNCHGAME](https://github.com/sebhc/sebhc/blob/master/wiki/H8-MSX-GRAPHICS-KIT/Screenshot%202024-07-30%20065825.png)

MSX8 will load and launch the game. It should be visible on your HDMI monitor that is plugged in to the Tang Nano HDMI port.

![MSX8LAUNCHED](https://github.com/sebhc/sebhc/blob/master/wiki/H8-MSX-GRAPHICS-KIT/Screenshot%202024-07-30%20065856.png)

### SYNC GAME CONTROLLERS

To sync your game controllers just put them in discovery mode and it should sync with the ESP32 bluetooth module automatically. It could take up to a minute or so to be discovered so just wait until it connects.
