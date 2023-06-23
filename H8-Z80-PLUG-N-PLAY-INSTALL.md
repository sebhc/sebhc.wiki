### H8-Z80 PLUG-N-PLAY INSTALLATION STEPS

[DB9 ADAPTER INSTALL](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUG-N-PLAY-INSTALL#db9-adapters)<br>
[BOARD INSTALL](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUG-N-PLAY-INSTALL#board-install)<br>
[H8-17 DISK CONTROLLER](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUG-N-PLAY-INSTALL#h8-17-disk-controller)<br>
[HSFE](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUG-N-PLAY-INSTALL#hsfe-hard-sector-floppy-emulator)<br>
[26 PIN TO 34 PIN ADAPTER](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUG-N-PLAY-INSTALL#26-pin-to-34-pin-adapter)<br>
[H8 Z80 CPU CARD](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUG-N-PLAY-INSTALL#h8-z80-org0-64k-z80-cpu-card)<br>
[ATX POWER BRIDGE](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUG-N-PLAY-INSTALL#atx-power-supply-bridge)<br>

After installing the cards go to [HOW TO DUPLICATE THE BOOT DISK](https://github.com/sebhc/sebhc/wiki/H8-Z80-PLUG-N-PLAY-INSTALL#duplicate-the-boot-disk)

#### DB9 ADAPTERS
Your kit includes 2 DB9 adapters for the H8-4 SERIAL I/O CARD. Plug them in as shown in the photos below
![STEP1](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/1h8-4-db9.jpg)<br>
![STEP2](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/2h8-4-db9-install1.jpg)<br>
![STEP3](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/3h8-4-db9-install2.jpg)<br>
![STEP4](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/4h8-4-db9-dual.jpg)<br>
#### BOARD INSTALL
<b>Very important to make sure the alignment of the pins matches the card edge connectors.</b> If the card is off by 1 pin you could damage the H8 power supply and/or the installed cards. There's a strong possibility one or more of the diodes on the backplane power supply will burn up if the card is not aligned properly when plugging in.<br>
![STEP5](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/5buss-alignment.jpg)<br>
![STEP6](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/6buss-installed.jpg)<br>
![STEP7](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/7h8-4-installed.jpg)<br>
#### H8-17 DISK CONTROLLER
Your kit includes the H8-17 disk controller card with HSFE (hard sector floppy emulator) and one bootable disk. The H8-17 is a hard sector disk controller card. The Heathkit H8 initially used a hard sector controller before switching to soft sector when they released the H37. Most of the software in the [disk library](https://github.com/sebhc/sebhc/wiki#software) are hard sector disk images in the H8D format. The included bootable disk has a program on it called H8DIMGR4 that allows you to create real disks from the disk images. You will need another [USB to SERIAL](https://www.amazon.com/Adapter-Chipset%EF%BC%8CDB9-Serial-Converter-Windows/dp/B0759HSLP1) cable that you will plug into port 340Q (channel 1) and the [H8DUtility](https://github.com/sebhc/sebhc/wiki#h8dutility) in order to create real disks from the disk images.<br>
![STEP8](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/8h8-17.jpg)<br>
#### HSFE (HARD SECTOR FLOPPY EMULATOR)
The [HSFE](https://github.com/sebhc/sebhc/wiki/HSFE-(Hard-Sector-Floppy-Emulator)) attaches to the H8-17 controller card and to the 3.5" disk drives. There are two 34 pin connectors on the HSFE - one is labeled CONTROLLER and the other one is labeled DRIVES. Use the 34 pin ribbon cables to connect the HSFE to the controller card and the drives.<br>
![STEP9](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/9hsfe.jpg)<br>
![STEP10](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/10hsfe-hookup.jpg)<br>
#### 26 PIN TO 34 PIN ADAPTER
The 26 to 34 pin adapter converts a typical USB floppy disk drive to 34 pin IDC drive. It plugs into the 26 pin flex cable of the USB drive. Be careful to not pull on the adapter as it may pull free from the flex cable. If this happens you will need to open up the drive and reconnect the flex cable to the adapter.<br> 
![STEP11](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/11floppy-idc-adapter.jpg)<br>
![STEP12](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/12floppy-idc-adapter2.jpg)<br>
![STEP13](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/13h8-17-h8-4-installed.jpg)<br>
#### H8-Z80-ORG0-64K Z80 CPU CARD
The H8 front panel has a 5 pin plug. You will need to plug this into the Z80 CPU board before powering up the computer. The Z80 CPU board is preconfigured with all jumpers in their proper positions.<br>
![STEP14](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/14h8-z80.jpg)<br>
![STEP15](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/15h8-z80-fp-plug.jpg)<br>
![STEP16](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/16h8-z80-fp-plugged-in.jpg)<br>
#### ALL CARDS INSTALLED
![STEP17](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/17-three-cards-installed.jpg)<br>
#### ATX POWER SUPPLY BRIDGE
You will need an ATX style power supply to power the HSFE and the floppy drives. The ATX power supply bridge will allow the power supply to power up without needing to plug it into an ATX motherboard. Just plug the bridge into the ATX motherboard plug and switch on the power supply.<br>
![STEP18](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/18-atx-bridge.jpg)<br>
![STEP19](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/19-atx-bridge2.jpg)<br>
![STEP20](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/20-atx-bridge-installed.jpg)<br>
![STEP21](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/21atxpowerswitch.jpg)<br>
![STEP22](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/22powerup.jpg)<br>
#### DUPLICATE THE BOOT DISK
One bootable disk is included with the kit. It's a good idea to back it up as soon as possible.

The default drive configuration on the boot disk is as follows:
SY0: (drive 0) is configured as a 40 track single sided drive.
SY1: (drive 1) is configured as a 80 track double sided drive.

The disk that is included with the kit is formatted as a 40 track single sided disk. In order to duplicate it we need to configure drive 1 (SY1:) to match the configuration of drive 0 (SY0:).

Boot to the HDOS prompt (>) and execute the following commands:
> SET SY1: 40TRK<br>
> SET SY1: SIDES 1<br>
> BYE<br>

The "BYE" command tells HDOS that we are done and to commit all changes to the disk and then dismount it. It will then prompt to insert a bootable disk and press RETURN.

![SET1](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/31HDOS-SET1.png)<br>

We have now configured SY1: to match the configuration of SY0: so we can now make a copy of the boot disk. Press RETURN to boot to HDOS again but this time drive 1 (SY1:) will be configured to match drive 0.

We now need to format a new disk in SY1: so that we can copy files to it.

**NOTE**: 3.5 inch floppy disks have a high density hole. This hole, when not covered, tells the drive to operate in high density mode. This will NOT work with Heathkit 8 bit computers. We need to cover it up so that the drive drops down to low density mode. Take some black tape and cover up the high density hole before formatting it.<br>
![HIGH DENSITY HOLE](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/FLOPPY-HIGH-DENSITY-HOLE.jpg)<br>

Insert a blank 3.5 inch disk (with high density hole covered up) in drive 1 (SY1:) and execute the following HDOS command:
> INIT<br>

![INIT1](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/32HDOS-INIT1.png)

Answer "YES" when asked to proceed.

For device type "SY1:"

![INIT2](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/33HDOS-INIT2.png)

Answer "YES" to erase and initialize the disk then for volume number type "1" and "SYSTEM DISK" for the label.

![INIT3](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/34HDOS-INIT3.png)

When done just press RETURN for media check and RETURN for bad sectors. Now at the "Ready?" prompt just type CTL-D until asked if you want to initialize more disks and then hit RETURN to exit INIT.

![INIT4](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/35HDOS-INIT4.png)

We should now have the boot disk in SY0: and the newly formatted disk in SY1:

Now we can copy all the files from the boot disk to the formatted disk.

Boot back into HDOS and at the prompt type:
> SYSGEN *.*

![SYSGEN1](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/36HDOS-SYSGEN1.png)

For "DESTINATION DEVICE" type "SY1:". The disks should already be in the drives so when asked to insert source disk just press RETURN and do the same when asked for the destination disk.

![SYSGEN2](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/37HDOS-SYSGEN2.png)

The copy will now begin.

When done you should see the following screen indicating 15 files copied:

![SYSGEN3](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/38HDOS-SYSGEN3.png)

The disk in SY1: is now a copy of the boot disk.

Boot back into HDOS and reset the drive configuration for SY1: by typing in the following commands:
> SET SY1: 80TRK<br>
> SET SY1: SIDES 2<br>
> BYE<br>

![SET2](https://github.com/sebhc/sebhc/blob/master/wiki/H8-Z80-PLUG-N-PLAY/STEPS/39HDOS-SET2.png)

When booting the new disk it might seem like it is stuck and not doing anything and you will see "SPACE" on the H8 front panel. Just hit the spacebar a couple times so HDOS can autodetect your baud rate. It should then proceed to the normal HDOS boot steps. You only have to do this once for a newly SYSGEN'd disk.

