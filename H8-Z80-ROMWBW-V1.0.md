Turn your H8 into a [RomWBW](https://github.com/wwarthen/RomWBW) CP/M computer
* 16MHz
* 115,200 baud on a H8-4
* 512K ROM
* 512K BANKED RAM (Z2 MMU)
* IDE INTERFACE (PPIDE 82C55)

[Win32DiskImager](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/win32diskimager-1.0.0-install.exe) for writing disk images to a CF card (local copy)

H8 Z80 ROMWBW CPU card runs pretty much all of the standard CP/M software:<br>
[Humongous CP/M software archive](http://cpmarchives.classiccmp.org/)<br>

[RomWBW ROM image](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/HEATH_STD-3.2.1.zip) for Heathkit H8 (V3.2.1 39SF040 115,200 baud)<br>
[RomWBW ROM FP image](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/HEATHFP_STD-3.2.1.zip) for Heathkit H8 with experimental front panel support (V3.2.1 39SF040 115,200 baud)<br>
[RomWBW ROM FP 9600 image](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/HEATH_STD9600-3.2.1.zip) with experimental front panel (V3.2.1 39SF040 9,600 baud)<br>

[RomWBW CF disk image](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/hd1k_combo.zip) bootable with all operating systems<br>

[RomWBW User's Guide](https://github.com/wwarthen/RomWBW/blob/master/Doc/RomWBW%20User%20Guide.pdf)<br>
[RomWBW ROM Applications Guide](https://github.com/wwarthen/RomWBW/blob/master/Doc/RomWBW%20ROM%20Applications.pdf)<br>
[RomWBW OS Applications Guide](https://github.com/wwarthen/RomWBW/blob/master/Doc/RomWBW%20Applications.pdf)

### UCSD P-System
[UCSD P-System](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/psys.zip) CF disk image. Write this to a CF card then boot by typing "2" and pressing enter from the RomWBW boot loader prompt.<br>
[UCSD P-System Manual PDF](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/MANUALS/UCSD%20p-System%20Users%20Manual.pdf)<br>

### PCB
![H8-Z80-ROMWBW-V10R3](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/H8-Z80-ROMWBW-V10R1.png)

Assembled board front mount with cable<br>
![RomWBW Z80 V1.0R1](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/IMG_3039.jpg)<br>
![RomWBW Z80 V1.0R1](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/IMG_3038.jpg)<br>

Alternate method to build so can mount CF to IDE adapter to the back of the card<br>
![RomWBW Z80 CF IDE rear mount](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/IMG_3046.jpg)<br>
![RomWBW Z80 rear mount 2](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/IMG_3047.jpg)<br>

Gerbers [H8 Z80 ROMWBW IDE V1.0R3 (ZIP)](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-ROMWBW/H8-Z80-ROMWBW-V10R3-GERBERS.zip)<br>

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

