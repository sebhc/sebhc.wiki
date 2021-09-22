# Disk Imaging Description
Disk imaging is where a real floppy disk is transferred to a PC via a serial port connection and saved as a digital copy. The digital copy can then be transferred back to the original computer and saved to a real floppy disk. For Heathkit computers the standard format for hard sector disk images is called H8D.

### H8D FORMAT
For Heathkit computers a hard sector floppy contains 10 sectors, each sector is 256 bytes. The H8D format is described below:

Track 0 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Track 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
..up to track 39..<br>
Track 39- 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Total disk image size = 40 tracks * 2560 bytes = 102,400 bytes

Heathkit computers also supported disks with 2 sides and up to 80 tracks for a total size of 409,600 bytes. These disk images are described below:

Track 0 - side 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Track 0 - side 2 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Track 1 - side 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Track 1 - side 2 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
..up to track 79..<br>
Track 79- side 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Track 79- side 2 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Total disk image size = 80 tracks * 2 sides * 2560 bytes = 409,600 bytes

### DISK IMAGING UTILITIES
[H89LDR](https://github.com/sebhc/sebhc/blob/master/software/Utilities/H89LDR9.zip) by Dwight Elvy<br>
[H8D Utility](https://github.com/sebhc/sebhc/blob/master/software/Utilities/H8DUtility.zip) by Les Bird with modifications by Darrell Pelan<br>


# Disk Imaging Steps

### HEATHKIT COMPUTER
<b>STEP 1:</b>
Remove all disks and try to boot the Heathkit. On the H89 press 'B' followed by 'ENTER'. On the H8 press '1' or '4' on the keypad. <b>This step is crucial as it will copy the disk routines from ROM to RAM.</b>

<b>STEP 2:</b>
Key in the code for the bootstrapper. On the H89 this code will be entered from the console prompt by typing 'S 43000'. On the H8 this code will be entered using the H8 front panel keypad (press 'MEM' then enter 043000 then press 'ALT' and enter the byte code).
<pre>
043000  257
043001  323
043002  343
043003  323
043004  341
043005  323
043006  344
043007  075
043010  323
043011  343
043012  076
043013  014
043014  323
043015  340
043016  257
043017  323
043020  341
043021  076
043022  007
043023  323
043024  343
043025  333
043026  345
043027  333
043030  340
043031  041
043032  037
043033  043
043034  021
043035  132
043036  046
043037  333
043040  345
043041  037
043042  322
043043  037
043044  043
043045  333
043046  340
043047  022
043050  033
043051  351
</pre>

<b>STEP 3:</b>
Run the program by typing 'GO 43000' on the H89 or by setting PC to 043.000 and pressing 'GO' on the H8.

When the above steps are complete the Heathkit computer will wait for the H89LDR app to be uploaded from the PC via the 340Q serial port.

### PC COMPUTER
<b>STEP 1:</b>
Launch H8D Utility and enter the Disk Imaging section. If using H8D Utility V2.x click the 'CREATE' button. If using H8D Utility V3 click the 'DISK IMAGER' button.

<b>STEP 2:</b>
Click the 'SEND LDR' button. The loader program will now be uploaded to the Heathkit computer over the serial port connection.

<b>STEP 3:</b>
