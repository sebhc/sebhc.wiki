<b>F18A CLONE</b> is a TMS9918 emulator running on a Tang Nano 9K FPGA<br>
<br>
[F18A DOCUMENTATION](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18A%20documentation.pdf) for accessing the extended features of the F18A FPGA graphics<br>
<br>
For details and to download Gerbers see the Github page here: [F18A-CLONE GITHUB](https://github.com/lfantoniosi/tn9k_f18a/tree/main)<br>
Amazon link for the Tang Nano 9K ($25): [Tang Nano 9K](https://www.amazon.com/Sipeed-Development-Board-GW1NR-9-RISC-V/dp/B0BCXYWV3T)<br>
Video from Luis (RenderEng) on how he did it: [YouTube](https://www.youtube.com/watch?v=O00kkVG-j8U)<br>
All V1 Github files zipped up: [F18A Clone Github Main](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/tn9k_f18a-main.zip)<br>
F18A Clone V1 file stream for Tang Nano 9K: [tn9k_f18a.fs](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/tn9k_f18A.fs)<br>
GoWin software for programming the Tang Nano 9K: [V1.9.8.11](https://drive.google.com/file/d/1lB1vCNhVgvPf0qITUEax5nn2ccpB3HWh/view?usp=sharing)<br>
[Beginners Guide](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/Programming_Tang_Nano_9K_for_H8-8-3.txt) To Programming the Tang Nano 9K by Joe Travis<br>
HDMI repeater - this prevents the TV/monitor from powering up the F18 and thus not starting up properly: [HDMI REPEATER](https://www.amazon.com/COWEEN-Repeater-Amplifier-Extender-Transmission/dp/B01GHL72XS/ref=sr_1_3)<br>
<br>
Some HDMI TVs will not work with the F18A-CLONE. If you don't see any display from the F18A-CLONE try a different TV or a computer monitor with HDMI input. My 32" Samsung TV would NOT work but my 24" HP monitor works great.<br>
<br>
### DIP SWITCH SETTINGS

```
USR1 - 32 sprite per line (TMS9918), 8 sprites per line (V9958)
USR2 - scanlines
USR3 - pin 37: gromclk (on), cpuclk (off)
USR4 - pin 38: cpuclk (on), NC (off)

TMS9918A: (NABU-PC, CX5M)
USR3 - on
USR4 - on

TMS9928/29A
USR3 - on
USR4 - off

TMS9918
USR3 - on
USR4 - on

TMS9128/29
USR3 - off
USR4 - off
```

<br>
![F18A-CLONE ASSEMBLED](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18A-CLONE.jpg)<br>
![F18A-CLONE ASSEMBLED 2](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18A-CLONE-ASSEMBLED1.jpg)<br>
<br>
Installed in a NABU Personal Computer<br>
![NABU INSTALLED 1](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18A-CLONE-NABU-INSTALLED1.jpg) 
![NABU INSTALLED 2](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18A-CLONE-NABU-INSTALLED2.jpg) 
![NABU INSTALLED 3](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18A-CLONE-NABU-INSTALLED3.jpg)<br>
<br>
Test screen displays on HDMI port when programmed properly<br>
![F18A CLONE TEST SCREEN](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18A-CLONE-TEST-SCREEN.jpg)<br>
<br>
NABU screen on HDMI port<br>
![F18A-CLONE NABU SCREEN](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18A-CLONE-NABU-SCREEN.jpg)<br>
<br>
F18A CLONE on a HA8-3 Color Graphics Card<br>
![F18 ON HA-8-3](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18-ON-HA-8-3.jpg)<br>
<br>
F18A CLONE on a HA8-3 Color Graphics Card with my extender card<br>
![F18 ON HA-8-3 WITH EXTENDER](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18-ON-HA-8-3-WITH-EXTENDER.jpg)<br>
<br>
F18A CLONE color bars on HDMI from HA8-3 Color Graphics Card<br>
![F18 HA-8-3 COLOR BARS ON HDMI](https://github.com/sebhc/sebhc/blob/master/wiki/F18ACLONE/F18-HA-8-3-COLORBARS.jpg)<br>
<br>
I designed a new H8 color graphics card that has the F18 adapter board built-in so that you can just plug the Tang Nano 9K directly into the card. This gives you direct to HDMI output so no need for any kind of scan converters. Quality is fantastic.<br>
[H8-8-3-F18 GRAPHICS CARD](https://github.com/sebhc/sebhc/wiki/HA-8-3)<br>
![H8-8-3-F18 R6](https://github.com/sebhc/sebhc/blob/master/wiki/HA-8-3/H8-3-V10R6.png)<br>
![H8-8-3-F18 INSTALLED](https://github.com/sebhc/sebhc/blob/master/wiki/HA-8-3/H8-8-3-F18-INSTALLED.jpg)<br>
![WARLORDS](https://github.com/sebhc/sebhc/blob/master/wiki/HA-8-3/IMG_2767.jpg)<br>
