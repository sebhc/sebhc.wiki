# Disk Imaging Description
Disk imaging is where a real floppy disk is transferred to a PC via a serial port connection and saved as a digital copy. The digital copy can then be transferred back to the original computer and saved to a real floppy disk. For Heathkit computers the standard format for hard sector disk images is called H8D and for soft sector disks it is H37.

### H8D FORMAT
For Heathkit computers a hard sector floppy contains 10 sectors, each sector is 256 bytes. The H8D format is described below:
```
Track 0 - 10 sectors - 256 bytes each - total track size = 2560 bytes
Track 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes
..up to track 39..
Track 39- 10 sectors - 256 bytes each - total track size = 2560 bytes
Total disk image size = 40 tracks * 2560 bytes = 102,400 bytes
```
Heathkit computers also supported disks with 2 sides and up to 80 tracks for a total size of 409,600 bytes. These disk images are described below:
```
Track 0 - side 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes
Track 0 - side 2 - 10 sectors - 256 bytes each - total track size = 2560 bytes
Track 1 - side 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes
Track 1 - side 2 - 10 sectors - 256 bytes each - total track size = 2560 bytes
..up to track 79..
Track 79- side 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes
Track 79- side 2 - 10 sectors - 256 bytes each - total track size = 2560 bytes
Total disk image size = 80 tracks * 2 sides * 2560 bytes = 409,600 bytes
```
### H37 FORMAT
Soft sector formats for Heathkit computers have a variety of different parameters:
* HDOS Single density, One or Two sided, 40 or 80 track: 10 sectors per track, 256 bytes per sector.
* HDOS Double density, One or Two sided, 40 or 80 track: 16 sectors per track, 256 bytes per sector.
* CP/M, Double density, 40 or 80 track: 5 sectors per track, 1024 bytes per sector.
* ZDOS, Double density, One or Two sided, 40 track, 8 sectors per track, 512 bytes per sector.
* MSDOS, Double density, One or Two sided, 40 track, 9 sectors per track, 512 bytes per sector.
```
Track 0 - side 1 - <n> sectors - <n> bytes each - total track size = 2560,4096,4608,5120 bytes
Track 0 - side 2 - <n> sectors - <n> bytes each - total track size = 2560,4096,4608,5120 bytes
Track 1 - side 1 - <n> sectors - <n> bytes each - total track size = 2560,4096,4608,5120 bytes
Track 1 - side 2 - <n> sectors - <n> bytes each - total track size = 2560,4096,4608,5120 bytes
..up to track 79..

[32 bytes appended to end of disk data]
SPT=aa SSZ=bbbb TRK=cc SID=d eee
where
[aa]  = 05,08,09,10,16
[bbbb]= 0256,0512,1024
[cc]  = 40,80
[d]   = 1,2
[eee] = FM,MFM

Total disk image size:
2560 x 40 track x 1 side = 102,400 bytes
2560 x 40 track x 2 side = 204,800 bytes
2560 x 80 track x 1 side = 204,800 bytes
2560 x 80 track x 2 side = 409,600 bytes
4096 x 40 track x 1 side = 163,840 bytes
4096 x 40 track x 2 side = 327,680 bytes
4096 x 80 track x 1 side = 327,680 bytes
4096 x 80 track x 2 side = 655,360 bytes
4608 x 40 track x 1 side = 184,320 bytes
4608 x 40 track x 2 side = 368,640 bytes
4608 x 80 track x 1 side = 368,640 bytes
4608 x 80 track x 2 side = 737,280 bytes
5120 x 40 track x 1 side = 204,800 bytes
5120 x 40 track x 2 side = 409,600 bytes
5120 x 80 track x 1 side = 409,600 bytes
5120 x 80 track x 2 side = 819,200 bytes
```
### DISK IMAGING UTILITIES
[H89LDR](https://github.com/sebhc/sebhc/blob/master/software/Utilities/H89LDR9.zip) by Dwight Elvy<br>
[H8D Utility](https://github.com/sebhc/sebhc/blob/master/software/Utilities/H8DUtility.zip) by Les Bird with modifications by Darrell Pelan<br>
[Disk Image Utility Github](https://github.com/DarrellH89/DiskImageUtility) by Darrell Pelan for converting image formats to use with GoTek Floppy Emulators<br>
[Disk Image Utility Zip](https://github.com/DarrellH89/DiskImageUtility/tree/master/DiskUtility/Zip%20Files) repository with the latest version by Darrell Pelan for converting image formats (CP/M, HDOS, MS-DOS) to use with GoTek Floppy Emulators. Includes doc, FlashFloppy config files, test images<br>

# Disk Imaging Steps

Refer to Glenn Roberts' excellent REMarks article here: [REMarks Issue 3](https://sebhc.github.io/sebhc/REMarks/REMarks%20Issue%203%20-%201%20January%202021.pdf)
