## FRONT PANEL 2MHZ ADAPTER

H8 FP 2MHZ adapter will allow any H8 front panel to support CPU boards that are higher than 2MHZ speed. It does this by locking the front panel speed to 2MHZ clock speed. The H8 front panel generates interrupts at 500HZ at 2MHZ. It normally clocks itself via the back plane on pin 22 which is the clock speed of the CPU board. The adapter overrides this clock speed, for example if a CPU board is running at 8MHZ, and locks the speed to 2MHZ so the front panel will operate properly with high speed CPU boards.

#### ORIGINAL FRONT PANEL INSTALLATION
The adapter plugs into IC103 (MC14040). On an original H8 front panel the installation looks like this:<br>
![H8FP2MHZ-1](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP2MHZ/H8FPORIG.jpg)<br>

A close up shows the orientation of the adapter in the IC103 socket:<br>
![H8FP2MHZ-2](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP2MHZ/H8FPORIGCLOSEUP.jpg)<br>

#### LES BIRD FRONT PANEL INSTALLATION
On a LES BIRD or NORBERTO front panel the installation looks like this:<br>
![H8FP2MHZ-3](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP2MHZ/H8FPLESBIRD.jpg)<br>

A close up shows the orientation of the adapter in the IC103 socket:<br>
![H8FP2MHZ-4](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP2MHZ/H8FPLESBIRDCLOSEUP.jpg)<br>

[GERBERS](https://github.com/sebhc/sebhc/blob/master/wiki/H8FP2MHZ/H8FP-2MHZ-ADAPTER-GERBERS.zip) for 2MHZ FP ADAPTER<br>

