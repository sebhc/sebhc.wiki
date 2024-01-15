The LM555 to TL7705 adapter converts any CPU board that uses a LM555 or NE555 as a reset controller to instead use the much more reliable TL7705. In many cases the LM555 would not power up the CPU board properly which would mean once you applied power you would need to do a front panel reset to bring the CPU board to life. The TL7705 prevents that issue by properly monitoring the power to the CPU board and once it is stable it resets the CPU board. This means everytime you power on the system the CPU board will power up properly.

The adapter looks like this<br>
![LM555TOTL7705](https://github.com/sebhc/sebhc/blob/master/wiki/LM555TOTL7705/IMG_3916.jpg)<br>

The location of the adapter on the RomWBW board is here<br>
![ROMWBW WITH TL7705 ADAPTER](https://github.com/sebhc/sebhc/blob/master/wiki/LM555TOTL7705/IMG_3912.jpg)<br>

The adapter plugs into U19 on the RomWBW CPU board<br>
![U19 ROMWBW](https://github.com/sebhc/sebhc/blob/master/wiki/LM555TOTL7705/IMG_3917.jpg)<br>

The adapter orientation is as shown here<br>
![TL7705 ADAPTER ORIENTATION](https://github.com/sebhc/sebhc/blob/master/wiki/LM555TOTL7705/IMG_3915.jpg)<br>

Just line up the pins with the socket and push the adapter in

