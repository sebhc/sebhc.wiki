The H37/Z89-37 uses the Western Digital WD1797 disk controller chip. It is possible to directly program the chip by-passing the ROM. The advantage to doing this is so that copies of a disk can be read sector-by-sector and track-by-track and transmitted over a serial port thereby creating an image of the disk. Additionally by-passing the ROM and programming the WD1797 directly allows to read and create images of other soft-sector formats such as for the PC and Z100 platform.

On this Wiki page I will document the steps necessary to accomplish this task.

[WD1797 Data Sheet](https://github.com/sebhc/sebhc/blob/master/wiki/WD1797/FD179X-02_Data_Sheet_May1980.pdf)

### GOTCHA'S
* When sending a command to FD.CMD always make sure the latch has been switched to command/data (CALL H37CMD) mode otherwise the system will sit doing nothing waiting for an INT4.
* Make sure to set the return address before issuing a command to FD.CMD (LXI H,<adr> SHLD BLKICW) so when the command is complete and INT4 is triggered it knows where to return to.
* Make sure the drive is selected (CALL SELDRV) before stepping or reading otherwise the system will sit and do nothing.

### CONSTANTS
```
**      H37DEF - H37 DISK CONTROLLER DEFINITIONS

DK.PORT EQU     170Q    BASE UART PORT

FD.STAT EQU     DK.PORT+2       STATUS PORT
FD.CMD  EQU     DK.PORT+2       COMMAND PORT
FD.TRK  EQU     DK.PORT+3       TRACK REGISTER
FD.SEC  EQU     DK.PORT+2       SECTOR REGISTER
FD.DAT  EQU     DK.PORT+3       DATA PORT
DK.CON  EQU     DK.PORT         CONTROL PORT
DK.INT  EQU     DK.PORT+1       INTERFACE CONTROL

**      COMMANDS SENT TO FD.CMD

FDC.RST EQU     00000000B       RESTORE
FDC.SEK EQU     00010000B       SEEK TRACK IN FD.TRK
FDC.STP EQU     00100000B       STEP IN SAME DIR AS LAST
FDC.STI EQU     01000000B       STEP IN
FDC.STO EQU     01100000B       STEP OUT

FDC.RDS EQU     10000000B       READ SECTOR
FDC.WTS EQU     10100000B       WRITE SECTOR

FDC.RDA EQU     11000000B       READ ADDRESS
FDC.RDT EQU     11100000B       READ TRACK
FDC.WTT EQU     11110000B       WRITE TRACK

FDC.FI  EQU     11010000B       FORCE INTERRUPT (Terminate w/o interrupt)

**      OPTIONS FOR FDC.RST THRU FDC.STO

FDF.UTR EQU     00010000B       UPDATE TRACK REGISTER
FDF.HLB EQU     00001000B       LOAD HEAD AT BEGINING
FDF.VRF EQU     00000100B       VERIFY DESTINATION

FDF.S6  EQU     00000000B       STEP  6 MS
FDF.S12 EQU     00000001B       STEP 12 MS
FDF.S20 EQU     00000010B       STEP 20 MS
FDF.S30 EQU     00000011B       STEP 30 MS

**      OPTIONS FOR FDC.RDS THRU FDC.WTT

FDF.MRF EQU     00010000B       MULTY RECORD FLAG
FDF.SLF EQU     00001000B       SECTOR LENGTH SHIFT RIGHT
FDF.DLF EQU     00000100B       15 (30) MS DELAY
FDF.SS1 EQU     00000010B       SELECT SIDE 1
FDF.DDM EQU     00000001B       DELETED DATA MARK

**      OPTIONS FOR FDC.FI      (Force interrupt)

FDF.IMI EQU     00001000B       IMMEDIATE
FDF.IND EQU     00000100B       INDEX
FDF.RNR EQU     00000010B       READY TO NOT READY
FDF.NRR EQU     00000001B       NOT READY TO READY

**      ROM MEMORY LOCATIONS
DLY     EQU     53A
UIVEC   EQU     40037A          USER INTERRUPT VECTOR
BLKICW  EQU     40067A          INTERRUPT RETURN ADDRESS
AIO.UNI EQU     41061A          CURRENT DEVICE (0,1 OR 2)

**      STATUS BIT DEFINITIONS

FDS.NRD EQU     10000000B       NOT READY
FDS.WPV EQU     01000000B       WRITE PROTECT
FDS.HLD EQU     00100000B       HEAD IS LOADED
FDS.RTE EQU     00100000B       RECORD TYPE
FDS.WTF EQU     00100000B       WRITE FAULT
FDS.SEK EQU     00010000B       SEEK ERROR
FDS.RNF EQU     00010000B       RECORD NOT FOUND
FDS.CRC EQU     00001000B       CRC ERROR
FDS.TK0 EQU     00000100B       OVER TRACK ZERO
FDS.LDT EQU     00000100B       LOST DATA
FDS.IND EQU     00000010B       INDEXZ PULSE
FDS.DRQ EQU     00000010B       DATA REQUEST
FDS.BSY EQU     00000001B       BUSY

*       BITS SET IN DK.CON

CON.EI  EQU     00000001B               ENABLE INT-REQ
CON.DRQ EQU     00000010B               ENABLE DRQ INTERRUPT
CON.MFM EQU     00000100B               SET MFM RECORDING
CON.MO  EQU     00001000B               ALL MOTORS ON
CON.DS0 EQU     00010000B               DRIVE 0
CON.DS1 EQU     00100000B               DRIVE 1
CON.DS2 EQU     01000000B               DRIVE 2
CON.DS3 EQU     10000000B               DRIVE 3


*       Bits set to select alternate registers

CON.CD  EQU     00000000B               SELECT COMMAND/DATA
CON.ST  EQU     00000001B               SELECT SECTOR/TRACK
```
### TURNING ON DRIVE STORED IN AIO.UNI
```
*
BITS    EQU     *
        PUSH    PSW
        MVI     A,10000000B
        INR     B
BITS1   RLC
        DCR     B
        JNZ     BITS1
        MOV     C,A
        POP     PSW
        ORA     C
        RET
* DISK DRIVE UNIT TO WD1797 BITS
UNIBITS EQU     *
        LDA     AIO.UNI
        ADI     4
        MOV     B,A
        XRA     A
        CALL    BITS
        RET
* SELECT AIO.UNI
SELDRV  EQU     *
        CALL    H37CMD
        CALL    UNIBITS
        ORI     CON.MO+CON.EI+CON.MFM
        STA     CONCMD
        OUT     DK.CON
        EI
        MVI     A,300/2
        CALL    DLY
        RET
```
### TURNING OFF DRIVES
```
* DESELECT ALL DRIVES
DSLDRV  EQU     *
        MVI     A,FDC.FI
        OUT     FD.CMD
        XRA     A
        OUT     DK.CON
        RET
```
### SWITCHING PORT LATCH FROM SECTOR/TRACK MODE TO COMMAND/DATA MODE
```
* FLIP LATCH TO COMMAND MODE
H37CMD  EQU     *
        MVI     A,CON.CD
        OUT     DK.INT
        RET
* FLIP LATCH TO SECTOR/TRACK MODE
H37TRK  EQU     *
        MVI     A,CON.ST
        OUT     DK.INT
        RET
```
### SETTING UP INT4
```
* INT4 ROUTINE
MYINT   EQU     *
        IN      FD.STAT
        POP     H
        LHLD    BLKICW
        EI
        PCHL
* SET UP INTERRUPT 4 VECTOR
SUPINT  EQU     *
        LXI     H,MYINT
        SHLD    UIVEC+9+1
        MVI     A,MI.JMP
        STA     UIVEC+9
        RET
```
### STEP DRIVE IN
```
* WAIT HERE UNTIL INTERRUPT JUMPS TO BLKICW
WAITINT EQU     *
        JMP     WAITINT
*
STPIN   EQU     *
        CALL    SELDRV
        LXI     H,STPI2
        SHLD    BLKICW
STPI1   EQU     *
        MVI     A,FDC.STI+FDF.S20
        OUT     FD.CMD
        JMP     WAITINT
STPI2   EQU     *
        CALL    DLY40
        RET
```
### STEP DRIVE OUT
```
WAITINT EQU     *
        JMP     WAITINT
*
STPOUT  EQU     *
        CALL    SELDRV
        LXI     H,STPO2
        SHLD    BLKICW
STPO1   EQU     *
        MVI     A,FDC.STO+FDF.S20
        OUT     FD.CMD
        JMP     WAITINT
STPO2   EQU     *
        CALL    DLY40
        RET
```
### SEEK TO TRACK 0
```
WAITINT EQU     *
        JMP     WAITINT
* SEEK TO TRACK 0
SEEK0   EQU     *
        CALL    SELDRV
        LXI     H,SEEKD
        SHLD    BLKICW
        MVI     A,FDC.RST+FDF.S20
        OUT     FD.CMD
        JMP     WAITINT
SEEKD   EQU     *
        MVI     E,10            STEP IN 10 TIMES
        LXI     H,SEEKD2
        SHLD    BLKICW
SEEKD1  EQU     *
        MVI     A,FDC.STI+FDF.S20
        OUT     FD.CMD
        JMP     WAITINT
SEEKD2  EQU     *
        DCR     E
        JNZ     SEEKD1
* DOUBLE RESTORE
        LXI     H,SEEKD3
        SHLD    BLKICW
        MVI     A,FDC.RST+FDF.S20
        OUT     FD.CMD
        JMP     WAITINT
SEEKD3  EQU     *
        CALL    DLY40           HEAD SETTLE TIME
        RET
```
### SELECTING DENSITY (FM VS MFM)
```
* DOUBLE DENSITY (MFM)
        MVI     A,CON.MO+CON.EI+CON.MFM
        OUT     DK.CON

* SINGLE DENSITY (FM)
        MVI     A,CON.MO+CON.EI+CON.FM
        OUT     DK.CON
```
### READ TRACK USING FDC.RDS
```
* DE=BUFFER - READ TRACK INTO BUFFER
READLP  EQU     *
        LXI     B,0             TOTAL BYTES READ
        LXI     H,READL2        RETURN ADDRESS
        SHLD    BLKICW
        CALL    H37CMD
        LDA     CONCMD          CON.MO+CON.EI+CON.MFM
        ORI     CON.DRQ
        OUT     DK.CON
* RDS=READ SECTOR
* DLF=15MS DELAY
* MRF=READ TO END OF TRACK
* SLF=SECTOR LEN SHIFT (128,256,512,1024)
* SS1=SIDE 1 FLAG
        XRA     A
        LDA     SIDE            0=SIDE 1,1=SIDE 2
        RAL                     IF A=1 THEN RAL=FDF.SS1
        ORI     FDC.RDS+FDF.DLF+FDF.MRF+FDF.SLF
        OUT     FD.CMD
        LXI     H,READL1
READL1  EQU     *               LOOP UNTIL IRQ4
        HLT                     WAIT FOR DRQ
        IN      FD.DAT
        STAX    D
        INX     D
        INX     B
        PCHL                    LOOP BACK TO READL1
READL2  EQU     *
        MVI     A,CON.MO
        OUT     DK.CON          TURN OFF SELECT BUT KEEP DRIVES ALIVE
        MOV     L,C
        MOV     H,B
        SHLD    RDCNT           STORE TOTAL BYTES READ FOR TRACK
        CALL    H37TRK
        IN      FD.SEC          SECTOR REGISTER CONTAINS LAST INDEX + 1
        DCR     A
        STA     SPERT           STORE SECTORS PER TRACK
        ORA     A               SECTORS PER TRACK == 0 MEANS BAD READ
        RNZ                     RETURN IF NOT ZERO (NO ERRORS)
        STC                     ERROR, SET CARRY FLAG
        RET
```
### FORMAT TRACK USING FDC.WTT
```
* FORMAT TRACK USING DDTT PARAMETERS
FMTTRK  EQU     *
        MVI     A,1
        STA     DDSEC           START SECTOR 1
        LDA     CURTRK
        STA     DDTRK
        LDA     SIDE            0 OR 1
        STA     DDSID
        LXI     D,SECBUF
* BUILD DD SECTOR BUFFER
FMTTR1  EQU     *
        LXI     H,DDTT
        MOV     A,M
        INX     H
        MOV     C,M
        INX     H
        CALL    WDAT            TRACK HEADER
FMTDD0  EQU     *
        LXI     H,DDTTA         SECTOR DATA
FMTDD1  EQU     *
        MOV     A,M
        INX     H
        MOV     C,M
        INX     H
        MOV     B,A
        ORA     C
        JZ      FMTDD2          END OF SECTOR DATA
        MOV     A,B
        CALL    WDAT
        JMP     FMTDD1
FMTDD2  EQU     *
        LDA     SPERT           SECTORS PER TRACK
        INR     A
        MOV     C,A
        LDA     DDSEC           GET CURRENT SECTOR
        INR     A               INCREMENT TO NEXT SECTOR
        STA     DDSEC
        CMP     C               REACHED LAST SECTOR?
        JNZ     FMTDD0          NO, SO DO ANOTHER
* WRITE THE TRACK
WRTTRK  EQU     *
        LDA     CONCMD          DS0+CON.MO+CON.EI+CON.MFM
        ORI     CON.DRQ         ADD DRQ
        OUT     DK.CON          EXECUTE COMMAND
        MVI     A,FDC.WTT+FDF.DLF
        MOV     L,A
        LDA     SIDE            0 OR 1
        RAL                     IF 1 THEN RAL=FDF.SS1
        ORA     L               ADD SIDE SELECT TO CMD
        LXI     H,WRTTR3        JUMP TO WRTTR3 WHEN DONE
        SHLD    BLKICW
        LXI     H,WRTTR2
        LXI     D,SECBUF
        LXI     B,0
        OUT     FD.CMD          EXECUTE COMMAND
WRTTR2  EQU     *
        HLT
        LDAX    D
        OUT     FD.DAT
        INX     D
        INX     B
        PCHL
WRTTR3  EQU     *
        MVI     A,150           WRITE GATE DELAY
WRTTR4  DCR     A
        JNZ     WRTTR4
        LDA     CONCMD
        OUT     DK.CON
        XRA     A
        LHLD    RDCNT
        MOV     A,H
        CMP     B
        JNZ     WRTTRE
        MOV     A,L
        CMP     C
        RZ
* WRITE ERROR RETURN WITH CARRY SET
WRTTRE  EQU     *
        STC
        RET
* REPEAT WRITE (A) INTO (DE) FOR (C) TIMES
WDAT    STAX    D
        INX     D
        DCR     C
        JNZ     WDAT
        RET
```
#### FORMAT PARAMETERS FOR DOUBLE/SINGLE DENSITY
```
* DOUBLE DENSITY PARAMETERS
DDTT    DB      04EH,40         GAP
DDTTA   DB      0,12
        DB      0F5H,3
        DB      0FEH,1          SECTOR HEADER
DDTRK   DB      0,1
DDSID   DB      0,1
DDSEC   DB      0,1
DDSIZ   DB      1,1
        DB      0F7H,1          GENERATE 2 CRC BYTES
        DB      04EH,22
        DB      0,12
        DB      0F5H,3
        DB      0FBH,1          DATA HEADER
DDDP1   DB      0AAH,128        SECTOR DATA
DDDP2   DB      0AAH,128
        DB      0F7H,1          GENERATE 2 CRC BYTES
        DB      04EH,43         GAP
        DB      0,0
* SINGLE DENSITY PARAMETERS
SDTT    DB      0FFH,32
SDTTA   DB      0,6
        DB      0FEH,1
SDTRK   DB      0,1
SDSID   DB      0,1
SDSEC   DB      0,1
SDSIZ   DB      1,1
        DB      0F7H,1
        DB      0FFH,11
        DB      0,6
        DB      0FBH,1
SDDP1   DB      0E5H,128
SDDP2   DB      0E5H,128
        DB      0F7H,1
        DB      0FFH,16
        DB      0,0
```
