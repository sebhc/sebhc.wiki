Board silkscreen scan<br>
![H8-FP-V11 2009 VERSION](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/H8-FP_V11-SilkS_Cmp.jpg)<br>
<br>
Details and assembly guide: <a href="https://sebhc.github.io/sebhc/pcbs/H8-FP_Construction.html">H8-FP Assembly</a><br>
<br>
New 1.2R1 2023 version with flex cable to backplane<br>
![H8-FP-V12R1-FLEX-CABLE](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/H8-FP-V12R2.png)<br>
[H8-FP-V1.2R1 GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/H8-FP-V12R1-Gerbers.zip)<br>

Adapter board for the V1.2R1 front panel to backplane<br>
![H8-FP-V12R1 TO BACKPLANE ADAPTER](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/H8-FP-V12-Adapter.png)<br>
The flex cables from the V1.2R1 front panel plug into this adapter and then the adapter plugs into the backplane. This means you don't have to build a complicated cable with crimp pins/housings to plug into the backplane anymore. Just buy off-the-shelf flex cables for cheap and use those instead<br>
[H8-FP-V1.2R1 ADAPTER GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/H8-FP-V12-Adapter-Gerbers.zip)<br>
<br>
![ZIF CONNECTOR THRU HOLE](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/26PFLEXCABLECONNECTOR.png)<br>
[26P ZIF CONNECTOR](https://www.mouser.com/ProductDetail/Amphenol-FCI/SLW26R-1C7LF?qs=XRaITl65jntB%252BrEE8i3qfw%3D%3D)<br>
![26P TYPE-A](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/26PFLEXCABLE.jpg)<br>
Flex cable for the H8-FP to Adapter [26 PIN FLEX CABLE - AMAZON](https://www.amazon.com/uxcell-Flexible-Cable-Ribbon-Player/dp/B07RWRX6YT/ref=sr_1_3?crid=2VR0EYCRIOWFB)<br>
<br><br>
![H8-FP-FRONT](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/H8-FP-FRONT.jpg)<br>
![H8-FP-INSTALLED](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/H8-FP-INSTALLED.jpg)<br>
![H8-FP-BACK](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/H8-FP-BACK.jpg)<br>
<br>
### LOW LEVEL FRONT PANEL ACCESS
<br>
RAW KEYCODES<br>

```
[7] [8] [9] [+]
[4] [5] [6] [-]
[1] [2] [3] [*]
[0] [.] [#] [/]

INP 360Q
0 = 1111.1110
1 = 1111.1100
2 = 1111.1010
3 = 1111.1000
4 = 1111.0110
5 = 1111.0100
6 = 1111.0010
7 = 1111.0000
8 = 1110.1111
9 = 1100.1111
. = 0000.1111
# = 0010.1111
/ = 0100.1111
* = 0110.1111
- = 1000.1111
+ = 1010.1111
```

LEDs will work up to 8MHz. The following code will display the raw keypad keycodes to the 9 LEDs on the front panel at up to 8MHz.

```
KEYP	EQU	360Q
DIGP	EQU	360Q
SEGP	EQU	361Q
*
	ORG	100H
*
START	EQU	$
	CALL	RDKEYP
	CALL	UPDLED0
	JMP	START
*
RDKEYP	EQU	$
	IN	KEYP
	MOV	C,A
	LDA	LASTKEY
	CMP	C
	RZ
	MOV	A,C
	STA	LASTKEY
	STA	LEDPAT
	RET
*
UPDLED0	EQU	$
	LDA	LEDNUM
	INR	A
	STA	LEDNUM
	CPI	10
	JNZ	UPDLED1
	MVI	A,1
	STA	LEDNUM
UPDLED1	EQU	$
	ORI	0F0H
*	ORI	0D0H		; MON LIGHT OFF
	OUT	DIGP
	LDA	LEDPAT
	OUT	SEGP
	RET
*
LEDNUM	DB	0
LEDPAT	DB	0
LASTKEY	DB	0
*
	END

```

Full 8080 source code for CP/M and pre-assembled COM file here: [FRONTP.ZIP](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP/FRONTP.zip)<br>

[raw keycodes to leds video](https://photos.app.goo.gl/Q3wk3WaRG5zXoPBD6)
