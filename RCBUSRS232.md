# RCBUS DUAL 16550 RS232 MODULE

A dual 16550 RS232 module for the RC2014. With RomWBW it reliably operates at 57,600 baud without hardware flow control and the throughput (upload/download) is about twice as fast as a SIO/2 at 115,200 baud. The clock for the UARTs is taken from the CLOCK pin on the buss and then divided by 4 (if running at 7MHz) or 2 (if running at 3MHz) to generate the 1.8MHz clock rate that the 16550s need.

<hr>

Frontside layout<br>
![RCBUSRS232FRONT](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUSRS232/RC2014RS232-V10R0.png)

Backside layout - NOTE: 4 capacitors soldered in on the back of the PCB<br>
![RCBUSRS232BACK](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUSRS232/RC2014RS232B-V10R0.png)

[GERBERS V1.0R0](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUSRS232/RC2014-RS232-V10R0-GERBERS.zip)

### PARTS LIST

```
2x  16C550 UART
2x  MAX232N 14 PIN
1x  74LS138 16 PIN
1x  74LS74  14 PIN
1x  1x3 PIN HEADER (DIV4/DIV2 JUMPER)
2x  2x5 PIN HEADER (DCE RS232 PORTS)
11x 1UF ceramic capacitor
1x  1x39 PIN R/A HEADER
1x  74LS03  14 PIN
1x  1x3 PIN HEADER (INTERRUPT JUMPER)
```

[DB9 to 2x5 RIBBON CABLE](https://www.amazon.com/Sydien-Serial-Female-Connector-Adapter/dp/B07Q2WCJZF) for plugging in your USB-to-serial cable

<hr>

#### ASSEMBLED VIEW

FRONTSIDE VIEW

![RCBUS16550FRONT](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUSRS232/RCBUS16550-FRONTSIDE.jpg)

<hr>

BACKSIDE VIEW

![RCBUS16550BACK](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUSRS232/RCBUS16550-BACKSIDE.jpg)

<hr>

Installed top down view

![RCBUS16550TOPDOWN](https://github.com/sebhc/sebhc/blob/master/wiki/RCBUSRS232/RCBUS16550-TOPDOWN.jpg)
