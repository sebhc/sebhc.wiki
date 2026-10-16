H8 floppy disk controller and RS232 multi-port<br>
* H17 hard sector controller
* WD37C65 soft sector controller
* 3 RS232 ports

Hard sector controller can be set to either 174Q for H8 mode or 274Q for RomWBW mode. When using with RomWBW the port must be changed otherwise it will interfere with the memory paging circuitry which is at 170Q-174Q.

Soft sector controller can be set to either 120Q or 270Q. Both ports will work in H8 or RomWBW. I recommend leaving the 4 jumpers in WBW mode at 120Q (0x50). Either port will work just fine in H8 or RomWBW modes.

##### SOFTWARE SUPPORT
See the H8FDT Github project [here](https://github.com/lesbird/h8fdt) for CP/M software support including a new CP/M BIOS that will boot directly from the soft sector controller.

##### FULLY ASSEMBLED BOARD
![FD-RS232 FULLY ASSEMBLED](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/FDRS232ASSEMBLED.jpg)<br>
<br>
LAYOUT<br>
##### V1.0R3 WITH DIP-40 WD37C65 CHIP<br>
[GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-FD-RS232-V10R3-GERBERS.zip)<br>
![H8-FD-RS232 V1.0R3 LAYOUT](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-Z80-ROMWBW-FD-V10R3-1024.png)<br>
<br>
##### V1.0R3 XRAY<br>
![H8-FD-RS232 XRAY](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-FD-RS232-XRAY.png)<br>
<br>
##### V1.0R4 WITH PLC44 WD37C65 CHIP<br>
[GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-FD-RS232-V10R4-GERBERS.zip)<br>
![H8-FD-RS232 V1.0R4 LAYOUT](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-Z80-ROMWBW-FD-V10R4-1024.png)<br>
<br>
##### V1.0R4 XRAY<br>
![V1.0R4 XRAY](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/H8-Z80-ROMWBW-FD-V10R4-XRAY-1024.png)<br>
<br>

### BOM

[Right angle edge connectors](https://www.amazon.com/Right-Female-Header-2-54mm-Connector/dp/B00R1M3JRQ?th=1) for plugging into H8 buss. Cut down to 25 pins. (QTY 10 from Amazon)

```
SEMICONDUCTORS
1x  74LS540
2x  74LS14
2x  74LS32
1x  74LS148
1x  74LS640
3x  74LS38
3x  74LS138
1x  74121N
3x  74LS00
1x  74LS42
1x  74LS273
1x  74LS367
2x  74LS161
1x  74LS74
1x  74LS155
2x  7805 5V REGULATOR
1x  78L12 +12V REGULATOR TO-92
1x  79L12 -12V REGULATOR TO-92
1x  16.000MHZ OSC DIP 14 (FULL CAN)
1x  1.8432MHZ OSC DIP 8 (HALF CAN)
3x  74188
3x  74189
3x  16C550
1x  S2350P
1x  WD37C65C PLL44 PACKAGE

PASSIVES
13x 470ohm 1/4 watt resistor
1x  150ohm bussed resistor pack (5 or 9 pin)
1x  1K bussed resistor pack (9 pin)
1x  220ohm 1/4 watt resistor
1x  0.001uf capacitor
1x  22pf capacitor
3x  2.2uf 50v electrolytic or 35v tant capacitor
25x 0.1uf filter caps
13x 5mm LEDs

MISC
2x  34 pin male box headers
10x 3 pin headers
3x  2x7 pin headers
6x  2x5 pin headers

```

<hr>

## WD37C65 DATA SHEET PROGRAMMING MANUAL
[PDF](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/WD37C65.pdf)<br>

## WD37C65 TRACK FORMAT
![WD37C65 TRACK FORMAT](https://github.com/sebhc/sebhc/blob/master/wiki/H8-FD-RS232/WD37C65-TRACK-FORMAT.png)<br>

## WD37C65 PROGRAMMING

#### BYTES PER SECTOR

```
ENCODED AS:
0 = 128
1 = 256
2 = 512
3 = 1024
```

#### VALID FORMATS

<b><u>5 1/4 INCH</u></b>

<b>FM</b>

```
SIZ  SC   GPL1 GPL2,3
128  12H  07H  09H
128  10H  10H  19H
256  08H  18H  30H
512  04H  46H  87H
1024 02H  C8H  FFH
2048 01H  C8H  FFH
```

<b>MFM</b>

```
SIZ  SC   GPL1 GPL2,3
256  12H  0AH  0CH
256  10H  20H  32H
512  08H  2AH  50H
1024 04H  80H  F0H
2048 02H  C8H  FFH
4096 01H  C8H  FFH
```

<b><u>3.5 INCH</u></b>

<b>FM</b>

```
SIZ  SC   GPL1 GPL2,3
128  0FH  07H  1BH
256  09H  0EH  2AH
512  08H  2AH  50H
```

<b>MFM</b>

```
SIZ  SC   GPL1 GPL2,3
256  0FH  0EH  36H
512  09H  1BH  54H
1024 05H  35H  74H
```

### PORTS

```
FDCMSR  EQU     50H
FDCDAT  EQU     51H
* DOR BITS
* 0=DRIVE SEL
* 1=N/A
* 2=/SOFT RESET
* 3=DMA EN
* 4=MOTOR 1 ENABLE
* 5=MOTOR 2 ENABLE
* 6=N/A
* 7=MODE SEL (WHEN /SOFT RESET) 1=SPECIAL 0=PC AT
FDCDOR  EQU     58H
* CCR CONTROL REGISTER
* 0=500K/250K IN PC/AT MODE
* 1=250K IF DRV=0/300K IF DRV=1 (JUMPER SELECT)
* 2=250K MFM/125K FM
* 3=125K FM
FDCCCR  EQU     48H
```

### SELECT DRIVE 0

```
DRV1ON  EQU     $
        MVI     A,00110100B
        OUT     FDCDOR
```

### SELECT DRIVE 1

```
DRV2ON  EQU     $
        MVI     A,00110101B
        OUT     FDCDOR
```

### DRIVES OFF

```
DRVOFF  EQU     $
        MVI     A,00000101B
        OUT     FDCDOR
```

### SEEK TO TRACK 0

```
* COMMAND BYTES TO SEEK TO TRACK 0 (RECALIBRATE)
* [COMMAND BYTES TO SEND],[COMMAND BYTE 1],[COMMAND BYTE 2],[EXPECTED RESULT BYTES]
CMDTRK0 DB      02H,07H,00H,00H
*
SEEK0   EQU     $
        LXI     H,CMDTRK0
        CALL    SNDCMD
        RET
```

### READ TRACK ID

```
*
CMDRDID DB      02H,4AH,00H,07H
* RESULT=ST0,ST1,ST2,CYL,SIDE,SEC,BYTES_PER_SEC
READID  EQU     $
        LXI     H,CMDRDID
        CALL    SNDCMD
        XRA     A
        RET
```

### READ ENTIRE TRACK

```
*                        DR  C   H   R   N  EOT GPL DTL RES
CMDRDTR DB      09H,42H,00H,00H,00H,00H,01H,10H,32H,00H,07H
* READ A TRACK
READTR  EQU     $
        LDA     CURHED  ; 0=SIDE 0, 1=SIDE 1
        STA     CMDRDTR+4
        RAL             ; IF SIDE=1 THEN MAKE IT 0000.0100
        RAL             ; AND ADD TO DRIVE BITS
        MOV     C,A
        LDA     ACTDRV  ; 0=NO DRIVE,1=DRIVE 1, 2=DRIVE 2
        DCR     A       ; MAKE DRIVE 0 THRU 3
        ORA     C       ; ADD IN SIDE BIT
        STA     CMDRDTR+2
        LDA     CURCYL  ; SET UP CYLINDER TO READ
        STA     CMDRDTR+3
        XRA     A       ; STARTING SECTOR
        STA     CMDRDTR+5
        LDA     CURSIZ  ; 0=128,1=256,2=512,3=1024
        STA     CMDRDTR+6
        MVI     A,10H   ; LAST SECTOR TO READ
        STA     CMDRDTR+7
        LXI     H,CMDRDTR
        CALL    SNDCMD  ; SEND READ TRACK CMD
* ON RETURN DATSIZ=COUNT OF BYTES READ AND DATBUF=CONTENTS
        XRA     A
        RET
*
ACTDRV  DB      0
CURCYL  DB      0
CURSEC  DB      0
CURHED  DB      0       ; 0=SIDE 1,1=SIDE 2
CURSIZ  DB      0       ; 0=128,1=256,2=512,3=1024

```

### FORMAT TRACK

```

* COMMAND BYTES TO FORMAT A TRACK - SOME CMD BYTES ARE FILLED IN BELOW
* BYTES TO SEND,CMD BYTE 1,CMD BYTE 2,CMD BYTE 3,CMD BYTE 4,CMD BYTE 5,CMD BYTE 6,RES BYTES EXPECTED
FMTTRK  DB      06H,4DH,00H,01H,10H,32H,0E5H,07H
*
FORMAT  EQU     $
        LXI     H,DATBUF
        MVI     C,12H   ; SECTORS TO FORMAT (18 IN THIS EXAMPLE)
        MVI     B,1     ; STARTING SECTOR
FMTRKL  EQU     $
* PREPARE BUFFER
        LDA     CURCYL  ; TRACK TO FORMAT
        MOV     M,A
        INX     H
        MVI     M,0     ; SIDE
        INX     H
        MOV     M,B     ; SECTOR NUMBER
        INX     H
        INR     B       ; ADVANCE TO NEXT SECTOR
        MVI     M,1     ; 1=256 BYTES PER SECTOR
        INX     H
        DCR     C
        JNZ     FMTRKL  ; LOOP UNTIL ALL SECTORS DONE
* BUFFER READY - SEND TO FLOPPY CONTROLLER
* DATBUF IS THE PREPARED BUFFER - REFERENCED IN HDLEXEC
        LXI     H,FMTTRK
        CALL    SNDCMD
        RET

```

### SEND COMMAND TO FDC

```
* SEND COMMAND TO FDC
SNDCMD  EQU     $
        MOV     C,M     ; BYTES TO SEND
        INX     H
SNDCMD1 EQU     $
        IN      FDCMSR
        ANI     080H
        JZ      SNDCMD1 ; LOOP UNTIL READY
        MOV     A,M     ; CMD BYTE
        INX     H
        OUT     FDCDAT
        DCR     C
        JNZ     SNDCMD1
        MOV     A,M     ; RESULT BYTES
        ORA     A
        RZ              ; RETURN IF NO BYTES EXPECTED
* IF BYTES EXPECTED THEN ENTER EXEC PHASE FOLLOWED BY RESULTS PHASE
SCWT    EQU     $       ; WAIT FOR READY
        IN      FDCMSR
        ANI     080H
        JZ      SCWT
```

### EXEC PHASE

```
* HANDLE EXEC PHASE
        DI              ; MAKE SURE NO INTERRUPTIONS
HDLEXEC EQU     $
        LXI     H,0000H
        SHLD    DATSIZ
        LXI     D,0000H
        LXI     H,DATBUF
HDLEXE0 EQU     $
        IN      FDCMSR
        CPI     0F0H
        JZ      SCRD    ; GO READ BYTE
        CPI     0B0H
        JZ      SCWR    ; GO WRITE BYTE
        ANI     020H    ; EXECUTION PHASE DONE?
        JNZ     HDLEXE0 ; NO KEEP GOING
        JMP     HDLRES  ; ELSE JUMP TO RESULTS PHASE
* WRITE TO FDC
SCWR    EQU     $
        MOV     A,M     ; CPU TO FDC
        OUT     FDCDAT
        INX     H
        INX     D       ; BYTES WRITTEN
        JMP     HDLEXE0
* READ FROM FDC
SCRD    EQU $
        IN      FDCDAT
        MOV     M,A
        INX     H
        INX     D       ; BYTES READ
        JMP     HDLEXE0
* DATA BUFFER BYTES
DATSIZ  DW      0
* PUT THIS AT THE END OF THE FILE SO ALL REMAINING
* ..RAM IS USED AS A DATA BUFFER
* BUFFER TO STORE BYTES FROM/TO FDC
DATBUF  EQU     $
```

### RESULT PHASE

```
* HANDLE RESULT PHASE
HDLRES  EQU     $
        XCHG
        SHLD    DATSIZ  ; SAVE BYTES WRITTEN/READ
        LXI     H,CMDRES
HDLRES0 EQU     $
        IN      FDCMSR
        ANI     0F0H
        CPI     0D0H    ; RQM=1,DIO=1,BUSY=1
        JZ      HDLRES1
        CPI     080H    ; DONE?
        JNZ     HDLRES0
        EI              ; RESULTS DONE RE-ENABLE INTERRUPTS
        XRA     A
        RET
HDLRES1 EQU     $
        IN      FDCDAT  ; READ RESULT BYTE
        MOV     M,A     ; STORE IN RESULT BUFFER
        INX     H
        JMP     HDLRES0
* RESERVE 8 BYTES FOR RESULTS
CMDRES  DB      0,0,0,0,0,0,0,0
```

