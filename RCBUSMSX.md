# RCBUS MSX GRAPHICS,SOUND AND JOYSTICK MODULE
One module that does it all.

What is it?<br>
* It has F18A TMS9918 Graphics on a Tang Nano 9K FPGA (outputs directly to HDMI) [F18A DOCUMENTATION](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18A%20documentation.pdf)
* It has AY-3-8910 Audio via 3.5mm phone jack
* It has two joystick ports on the AY-3 parallel ports (player 1 on A and player 2 on B)
* It has two 2x5 headers for the joystick ports so you can use off-the-shelf 2x5-to-DB9 cables
* Supports 3 button joysticks
* Just plug in any Atari-style off-the-shelf joystick into the DB9 cables
* Hardwired to MSX VDP (0x98) and PSG (0xA0)
* Play MSX games on your RC2014 with my [MSX8 game launcher](https://github.com/lesbird/MSX8)

### I/O PORTS
V1.0R3 PCB<br>
Out of the box the I/O ports do not match up with the MSX ports for the V1.0R3 board, however, with a single wire and a lifted pin the board can be modified to match the MSX ports. All you have to do is pull the 74LS02 and wire together pins 5 and 11 and then lift pin 11 when you insert it back into the socket. See this photo [RCBUSMOD FOR MSX PORTS](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUS/RCBUSMSXMOD1.jpg).

V1.0R4 PCB<br>
No changes needed. Put a wire strap on the back for PSG CTL to set it to 0xA0.

```
VDPDAT = 0x98
VDPCTL = 0x99

Unmodified V1.0R3 board (not MSX compatible)
PSGCTL = 0xA1
PSGDAT = 0xA0
PSGRIN = 0xA1

Modified V1.0R3 board or V1.0R4 (MSX compatible)
PSGCTL = 0xA0
PSGDAT = 0xA1
PSGRIN = 0xA2
```

[CODE SAMPLE](https://github.com/sebhc/sebhc/wiki/RCBUSMSX#reading-the-joysticks) to read the joysticks

### FRONT VIEW
![RCBUSMSX](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUS/RC2014MSX-V10R4-FRONT.png)

### BACK VIEW
![RCBUS MSX BACK VIEW](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUS/RC2014MSX-V10R4-BACK.png)

### WORKING PROTOTYPE
![RCBUSMSX PROTOTYPE](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUS/RCBUSMSXPROTO.jpg)

### FINAL BOARD DESIGN INSTALLED AND RUNNING
![RCBUSMSX V10R3](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUS/RCBUSMSX02-INSTALLED.jpg)

[Playing MSX GALAGA](https://youtu.be/glfst9nCEd0?si=nHKNlvYYSbmDG8Dq) YouTube video

[Playing MSX PAC-MAN](https://youtu.be/c4cM-h4SIVU?si=YlylK0tHzFe4l_SK) YouTube video

[Playing MSX RALLY-X](https://youtu.be/joOTw4eHan0?si=YVsxVW9G8Z_HQD1h) YouTube video

<hr>

[GERBERS V1.0R4](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUS/RC2014MSX-V10R4-GERBERS.zip) - V1.0R4 fixes MSX port addressing

[SCHEMATICS](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUS/RCMSX10R4.pdf) - PDF for V1.0R4

[TEST PROGRAMS](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUS/RC2014MSX.zip) - Joystick, graphics and MSX8 with 2 games

[BUILD STEPS](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUS/BUILDSTEPS/README.MD) - Follow these steps to build the board

### PARTS LIST
74LS138 - 16 PIN DIP<br>
74LS32  - 14 PIN DIP<br>
74LS74  - 14 PIN DIP<br>
74LS02  - 14 PIN DIP<br>
74LVC245- 20 PIN DIP (3 of them)<br>

AY-3-8910 or compatible sound chip<br>
[Tang Nano 9K](https://www.amazon.com/Sipeed-Development-Board-GW1NR-9-RISC-V/dp/B0BCXYWV3T?th=1) - Amazon for $25<br>

2x      - 2x5 headers<br>
3x      - 1N4149 or similar diode<br>
2x      - 1K resistor<br>
1x      - 100UF 25V capacitor<br>

1x      - 3.5mm audio jack (https://www.mouser.com/ProductDetail/490-SJ1-3525NG-GR)

2x      - 2x5 to DB9 cable for joysticks (https://www.amazon.com/Antrader-Serial-Bracket-Motherboard-Adapter/dp/B07FZZ34RD)<br>
2x      - 1x24 pin header (solder to board for Tang Nano - these usually come with the Tang Nano 9K kit)<br>
2x      - 1x24 pin female connector (solder to Tang Nano)<br>
1x      - 1x39 pin right angle header (plugs into RCBus backplane)<br>

### JOYSTICKS
With the 2x5 to DB9 cables (link posted above) you can plug in any off-the-shelf Atari 2600 compatible joystick. A few listed here:

[Hyperkin Ranger](https://www.amazon.com/Hyperkin-Premium-Gamepad-not-machine-specific/dp/B08227NQ3Z) - single button<br>
[CHILDMORY Atari 2600](https://www.amazon.com/CHILDMORY-Controller-Classic-Gamepad-Joysticks-Desktop/dp/B09ZQPRHZ7) - single button<br>
[JOY2B+](https://www.ebay.com/itm/335264512392?var=544898817776) - two button - Any JOY2B+ joystick should work as a 2 button joystick<br>

### F18A ON A TANG NANO 9K
For details on the Tang Nano 9K including how to program it with the F18A core see this page:<br>
[F18A TANG NANO 9K](https://github.com/sebhc/sebhc/wiki/F18A-TMS9918-FPGA-EMULATOR)<br>

### READING THE JOYSTICKS

Here's sample code to read the joysticks

```
PSGCTL	EQU	0A0H
PSGDAT	EQU	0A1H

* SET UP PSG FOR PORT A/B AS INPUT
	MVI	A,07H		; PSG REGISTER 7
	OUT	PSGCTL
	MVI	A,3FH		; PORT A/B INPUT (BIT 6,7 SET TO 0)
	OUT	PSGDAT
.
.
.
* READ PLAYER 1
	MVI	A,0EH		; READ PLAYER 1 ON REGISTER 14
	OUT	PSGCTL
	IN	PSGCTL
	MOV	B,A
	ANI	20H		; TRIGGER 1 ON?
	CZ	JP1B1A		; YES
	MOV	A,B
	ANI	40H		; TRIGGER 2 ON?
	CZ	JP1B2A		; YES
	MOV	A,B
	ANI	80H		; TRIGGER 3 ON?
	CZ	JP1B3A		; YES
	MOV	A,B
	ANI	01H		; UP?
	CZ	JP1UP		; YES
	MOV	A,B
	ANI	02H		; DOWN?
	CZ	JP1DN		; YES
	MOV	A,B
	ANI	04H		; LEFT?
	CZ	JP1LF		; YES
	MOV	A,B
	ANI	08H		; RIGHT?
	CZ	JP1RT		; YES
* READ PLAYER 2
	MVI	A,0FH		; READ PLAYER 2 ON REGISTER 15
	OUT	PSGCTL
	IN	PSGCTL
	MOV	B,A
	ANI	20H		; TRIGGER 1 ON?
	CZ	JP2B1A		; YES
	MOV	A,B
	ANI	40H		; TRIGGER 2 ON?
	CZ	JP2B2A		; YES
	MOV	A,B
	ANI	80H		; TRIGGER 3 ON?
	CZ	JP2B3A		; YES
	MOV	A,B
	ANI	01H		; UP?
	CZ	JP2UP		; YES
	MOV	A,B
	ANI	02H		; DOWN?
	CZ	JP2DN		; YES
	MOV	A,B
	ANI	04H		; LEFT?
	CZ	JP2LF		; YES
	MOV	A,B
	ANI	08H		; RIGHT?
	CZ	JP2RT		; YES
```