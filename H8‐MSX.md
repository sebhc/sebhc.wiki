# H8 MSX GRAPHICS CARD

- ESP32 WIRELESS CONTROLLER MODULE WITH JOYSTICLE2 FIRMWARE (XBOX, PS4, PS5, ETC)
- TANG NANO 9K WITH F18A TMS9918 GRAPHICS CORE
- DIRECT TO HDMI OUTPUT
- AY-3-8910 SOUND
- 3.5MM AUDIO JACK
- H8 (VDP @ 270Q, PSG @ 272Q) AND MSX MODE (VDP @ 0x98, PSG @ 0xA0)

Play MSX games using my [MSX8](https://github.com/lesbird/MSX8) ROM launcher

Playing [MSX Time Pilot](https://youtu.be/TU-SuUWWecc) (YouTube)

#### SYNC GAME CONTROLLERS
To sync your game controllers with the ESP32 just set your controller to discovery mode and the ESP32 should find it. It may take up to a minute so just be patient until it connects.

On the XBOX controller there's a button on the rear of the controller. Hold it down until the Xbox logo starts rapidly flashing.

![XBOX CONTROLLER SYNC](https://github.com/sebhc/sebhc/blob/master/wiki/H8MSX/XBOX-SYNC.jpg)

#### LAYOUT
![H8-MSX-V10R2](https://github.com/sebhc/sebhc/blob/master/wiki/H8MSX/H8-MSX-V10R2.png)

[GERBERS V1.0R2](https://github.com/sebhc/sebhc/blob/master/wiki/H8MSX/H8-MSX-V10R2-GERBERS.zip)

[ESP32 WROOM DEV BOARD (30 PIN)](https://www.amazon.com/ESP-WROOM-32-Development-Microcontroller-Integrated-Compatible/dp/B08D5ZD528?th=1) AMAZON 3 for $15<br>
[TANG NANO 9K](https://www.amazon.com/Sipeed-Development-Board-GW1NR-9-RISC-V/dp/B0BCXYWV3T?th=1) AMAZON $25<br>
[AY-3-8910](https://www.ebay.com/itm/126295490916) sound chip on eBay $10<br>
[YM-2149F QTY 5](https://www.aliexpress.us/item/3256804597914470.html) - AY-3-8910 compatible - lot 5 pcs for $4 from AliExpress<br>
[3.5MM JACK](https://www.mouser.com/ProductDetail/490-SJ1-3533) MOUSER $1.55<br>

ESP32 Bluepad32 project is here [BLUEPAD32 GITHUB](https://github.com/lesbird/bluepad32) - follow directions for ESP-IDF to flash to the ESP32 WROOM dev board

#### CHIPS

```
5x  74LVC245  DIP 20
3x  74LS540   DIP 20
1x  74LS640   DIP 20
2x  74LS02    DIP 14
1x  74LS74    DIP 14
1x  74LS32    DIP 14
1x  74LS139   DIP 16
1x  74LS138   DIP 16
1x  74LS08    DIP 14
1x  74LS07    DIP 14
2x  LM7805    5V REGULATOR
```

#### INSTALLED
![INSTALLED](https://github.com/sebhc/sebhc/blob/master/wiki/H8MSX/H8MSX1INSTALLED.jpg)

![CLOSEUP](https://github.com/sebhc/sebhc/blob/master/wiki/H8MSX/H8MSX2CLOSEUP.jpg)

![JUMPERS](https://github.com/sebhc/sebhc/blob/master/wiki/H8MSX/H8MSX3JUMPERS.jpg)
