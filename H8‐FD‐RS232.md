H8 floppy disk controller and RS232 multi-port<br>
* H17 hard sector controller
* WD37C65 soft sector controller
* 3 RS232 ports

Hard sector controller can be set to either 174Q for H8 mode or 274Q for RomWBW mode. When using with RomWBW the port must be changed otherwise it will interfere with the memory paging circuitry which is at 170Q-174Q.

Soft sector controller can be set to either 120Q or 270Q. Both ports will work in H8 or RomWBW. I recommend leaving the 4 jumpers in WBW mode at 120Q (0x50). Either port will work just fine in H8 or RomWBW modes.

LAYOUT<br>
V1.0R3 WITH DIP-40 WD37C65 CHIP<br>
[GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-FD-RS232-V10R3-GERBERS.zip)<br>
![H8-FD-RS232 V1.0R3 LAYOUT](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-Z80-ROMWBW-FD-V10R3-1024.png)<br>
<br>
V1.0R3 XRAY<br>
![H8-FD-RS232 XRAY](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-FD-RS232-XRAY.png)<br>
<br>
V1.0R4 WITH PLC44 WD37C65 CHIP<br>
[GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-FD-RS232-V10R4-GERBERS.zip)<br>
![H8-FD-RS232 V1.0R4 LAYOUT](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-Z80-ROMWBW-FD-V10R4-1024.png)<br>
<br>
V1.0R4 XRAY<br>
![V1.0R4 XRAY](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-Z80-ROMWBW-FD-V10R4-XRAY-1024.png)<br>
<br>
