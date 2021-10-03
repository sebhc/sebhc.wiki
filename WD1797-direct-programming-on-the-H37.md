The H37/Z89-37 uses the Western Digital WD1797 disk controller chip. It is possible to directly program the chip by-passing the ROM. The advantage to doing this is so that copies of a disk can be read sector-by-sector and track-by-track and transmitted over a serial port thereby creating an image of the disk.

On this Wiki page I will document the steps necessary to accomplish this task.

[WD1797 Data Sheet](https://github.com/sebhc/sebhc/blob/master/wiki/WD1797/FD179X-02_Data_Sheet_May1980.pdf)

### TURNING DISK DRIVES ON/OFF

### SWITCHING PORT LATCH FROM SECTOR/TRACK MODE TO COMMAND/DATA MODE

### SETTING UP INT4

### STEP DRIVE IN

### STEP DRIVE OUT

### SEEK TO TRACK

### SELECTING DENSITY (FM VS MFM)

### READ TRACK USING FDC.RDS

