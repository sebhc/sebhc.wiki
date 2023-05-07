As 34pin internal 3.5in floppy drive prices increase members of the SEBHC group decided to explore if the cheap USB drives can be converted to be used as 34 pin drives. SEBHC member Terry Smedley has taken it upon himself to dismantle a drive and explore this possibility. He discovered that the USB drives can indeed be converted for use as a 34pin internal drive.

"Yes, the cheap USB 3.5in floppy drives will work fine as an H17 drive with the HSFE.    Most of them use a clone of the TEAC FD05-HG drive.  I bought this one from Amazon to try the conversion:   https://www.amazon.com/dp/B00RXEWOAA  I don't believe there's anything special about the drive I selected - it was more or less a random pick from the Amazon offerings.

Inside the plastic case, I found a nothing-special 3.5in drive with a 26-pin interface.   Most of these external USB drives seem to use a "UF001F" 26-pin to USB floppy interface board.  Conveniently, this board has nice solder pads for all the even-numbered pins (the signal lines).  I removed - somewhat violently - the single IC that was on the UF001F interface board so there would be no contention on the control lines.  I then soldered a 15-conductor ribbon cable to each of the 13 solder pads plus Ground and VCC near the internal USB cable connector.  I Googled "26 pin to 34 pin floppy pinout" to find the mapping of the internal drive signals to a 34-pin floppy cable.  After making those 26-pin to 34-pin connections, the drive worked fine with the H17/HSFE on the Storage Controller board.  It was able to read disks I had previously created with an older 34-pin floppy.  

I didn't try it with the H37 controller,  although I am reasonably certain it will work.  If someone thinks they might actually pursue this path, let me know and I will test it as an H37 drive."

![26 pin to 34 pin schematic](https://github.com/sebhc/sebhc/blob/master/wiki/USBFloppyTo34Pin/26%20pin%20to%2034%20pin%20schematic.jpg)

![26 pin to 34 pin rewire 1](https://github.com/sebhc/sebhc/blob/master/wiki/USBFloppyTo34Pin/26%20pin%20to%2034%20pin.jpg)

![26 pin to 34 pin rewire 2](https://github.com/sebhc/sebhc/blob/master/wiki/USBFloppyTo34Pin/USB%20floppy%20rewire.jpg)

#### 26 TO 34 PIN ADAPTER
In 2023 Les Bird has developed a 26 pin to 34 pin adapter to simplify the process of using USB floppy drives with vintage computers. You can remove the USB adapter from the flex cable and plug the flex cable into the 26 to 34 pin adapter which turns the USB floppy drive into a 3.5" standard floppy disk drive with 34 pin connector and power plug.

You can grab the Gerbers [here](https://github.com/sebhc/sebhc/blob/master/wiki/USBFloppyTo34Pin/FLOPPYUSB34PIN-GERBERS.zip) and send them to [JLCPCB](https://jlcpcb.com/) to have PCBs made. Use MOUSER part #[649-SLW26R-1C7LF](https://www.mouser.com/ProductDetail/649-SLW26R-1C7LF) for the ZIF connector and MOUSER part #[571-1718264](https://www.mouser.com/ProductDetail/571-1718264) for the 4 prong power plug. If using a 34 pin twist cable set the DRVSEL for both drives to 1. If using a straight cable with no twist set the first drive to DRVSEL 0 and the second drive to DRVSEL 1.

RES1, RES2, MEDIA and DENSEL are NOT used.

![26to34-4](https://github.com/sebhc/sebhc/blob/master/wiki/USBFloppyTo34Pin/image2.jpeg)<br>
![26to34-1](https://github.com/sebhc/sebhc/blob/master/wiki/USBFloppyTo34Pin/IMG_2485.jpg) 
![26to34-2](https://github.com/sebhc/sebhc/blob/master/wiki/USBFloppyTo34Pin/IMG_2486.jpg)
![26to34-3](https://github.com/sebhc/sebhc/blob/master/wiki/USBFloppyTo34Pin/IMG_2487.jpg)<br>
![26 to 34 KICAD VIEW](https://github.com/sebhc/sebhc/blob/master/wiki/USBFloppyTo34Pin/26to34pin-adapter.png)
