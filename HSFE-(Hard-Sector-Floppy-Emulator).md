### HSFE
The <b>HSFE</b> was designed by our very own Chris Elmquist. The purpose is to emulate hard-sector pulses when using 3.5in floppy drives. Since all 3.5in disks are soft-sector there are no sector holes so the HSFE simulates these holes so the controller card thinks it is reading/writing to a hard-sector disk.

See the documentation here: [HSFE DOC](https://github.com/sebhc/sebhc/blob/master/wiki/HSFE/hsfe.pdf)<br>
[FIRMWARE](https://github.com/sebhc/sebhc/blob/master/wiki/HSFE/HSFE-FIRMWARE.zip) ATTINY2313<br>
[GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/HSFE/HSFE-GERBERS-V16.zip)

![HSFE1](https://github.com/sebhc/sebhc/blob/master/wiki/HSFE/HSFE1.jpg)

HSFE connected to two 3.5in floppy drives. Must use a standard PC-style floppy cable with a twist. The HSFE takes care of converting the drive select signals to the correct drive.

![HSFE2](https://github.com/sebhc/sebhc/blob/master/wiki/HSFE/HSFE2.JPG)

### HSFE TRICKS
It is possible to use a pair of drives for both H17 and H37 controllers (one controller at a time though). What this means is you can set up a pair of floppy drives in, say, an H77 cabinet and then hot swap them between H17 and H37 without ever changing the drive jumpers. The process to do this is as follows:
* With the drives in the cabinet, set both drives to be DS1 using the DS0,DS1,DS2,DS3 jumpers on the drive. Note that most 3.5in drives are already set to DS1 from the manufacturer.
* Connect the drives to a standard PC-style cable with a twist. Before the twist is drive A, after the twist is drive B.
* Plug the end of the cable into the "DRIVES" connector on the HSFE.
* When using the drives with the H37 set the jumper on the HSFE to "BYPASS" and set the switches to A2, B1. Connect the H37 controller cable to the "CONTROLLER" side of the HSFE.
* When using the drives with the H17 set the jumper on the HSFE to "ON" and set the switches to A0, B1. Connect the H17 controller cable to the "CONTROLLER" side of the HSFE.

The H17 requires the sector pulses and normal drive jumper settings are DS2 (drive A) and DS1 (drive B).<br>
The H37 does not require sector pulses (set BYPASS jumper on HSFE) and normal drive jumper settings are DS0 (drive A) and DS1 (drive B).
