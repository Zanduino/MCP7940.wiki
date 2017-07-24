Sample Arduino sketch to demonstrate setting, reading and calibrating an attached MCP7940 real time clock.  While there is at present no breakout board for this chip, it is available as a PDIP 8-pin package which makes it easy to implement in a breadboard or solder onto a homemade project.. The MCP7940 uses I2C communication which means that only 2 wires are needed to the microprocessor. The MCP7940 does need  3 specific components to function, a 32.768kHz crystal and two small capacitors.  The [datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/20002292B.pdf) specifies what sort of a crystal and how to compute the sizing of the 2 capacitors, in my case I could use a crystal with 6pF capacitance and two 6.2pF capacitors on my breadboard.

# Sample circuit
The image below shows the breadboard layout that I used for this sample program.
<img src="https://github.com/SV-Zanshin/MCP7940/blob/master/Images/MCP7940_bb.png" width="60%" align="center" /><br>

## Program Overview

## Details

