# Disk Imaging Description
Disk imaging is where a real floppy disk is transferred to a PC via a serial port connection and saved as a digital copy. The digital copy can then be transferred back to the original computer and saved to a real floppy disk. For Heathkit computers the standard format for hard sector disk images is called H8D.

### H8D FORMAT
For Heathkit computers a hard sector floppy contains 10 sectors, each sector is 256 bytes. The H8D format is described below:
```
Track 0 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Track 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
..up to track 39..<br>
Track 39- 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Total disk image size = 40 tracks * 2560 bytes = 102,400 bytes
```
Heathkit computers also supported disks with 2 sides and up to 80 tracks for a total size of 409,600 bytes. These disk images are described below:
```
Track 0 - side 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Track 0 - side 2 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Track 1 - side 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Track 1 - side 2 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
..up to track 79..<br>
Track 79- side 1 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Track 79- side 2 - 10 sectors - 256 bytes each - total track size = 2560 bytes<br>
Total disk image size = 80 tracks * 2 sides * 2560 bytes = 409,600 bytes
```
### DISK IMAGING UTILITIES
[H89LDR](https://github.com/sebhc/sebhc/blob/master/software/Utilities/H89LDR9.zip) by Dwight Elvy<br>
[H8D Utility](https://github.com/sebhc/sebhc/blob/master/software/Utilities/H8DUtility.zip) by Les Bird with modifications by Darrell Pelan<br>


# Disk Imaging Steps

Refer to Glenn Roberts' excellent REMarks article here: [REMarks Issue 3](https://sebhc.github.io/sebhc/REMarks/REMarks%20Issue%203%20-%201%20January%202021.pdf)
