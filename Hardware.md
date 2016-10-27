The main chips targeted by the code are the ATmega328P and the
ATtiny25/45/85.  I'm sure many other AVR chips would work with some
modifications.

The bus timings are loose, and the firmware was written with that in
mind to support internal oscillators, which are generally only accurate
to within +/-10% anyway.  The 8MHz standard oscillators will be too slow
to work with the current serial implemenation, but the 16MHz PLL of the
ATtinyX5 should be perfect.  8MHz is included in the code anyway,
for future planning.  Compile with -DHALF_SPEED to enable.

The "standard" configuration planned is an ATtiny45 (85 would also 
work, but *not* the V suffix parts), a 100nF capacitor, and 4.7kOhm 
pull-up resistor on the AVR reset line. The device will almost 
certainly run at 5V, both to handle the 16MHz speed and to interface 
with the bus.  To work with 3.3V masters, a simple voltage divider is 
sufficient given the low transfer clock speeds: a 2.2kOhm series 
resistor and a 3.3kOhm resistor to ground on the SPI MISO line can be 
used to drop the output signal to 3V. This line can also be left 
disconnected if no TALK commands will be used.

### Device Setup for the ATtiny45

PB0-PB2 are used for SPI communication. Tie PB0 to the SPI master MOSI 
line, PB1 to the SPI master MISO line (using a voltage divider if 
needed), and PB2 to the SPI master clock line. Also note the usual way 
to connect an AVR to a programmer via the [ICSP 
header](https://www.arduino.cc/en/Tutorial/ArduinoISP) if needed.

PB3 is unused.

PB4 is the ADB data connection.  This is high-impedance when not 
transmitting, and low when asserting (transmitting). It can be directly 
connected to the ADB data line (pin 1).  Some schematics recommend a 
pull-up resistor connected between the data line and the 5V line, but 
that is up to the implementer (TODO check this).

PB5 is the reset line and should be attached high via the 4.7kOhm 
resistor. This can also be connected to the programming header if 
needed.

In most cases the device should be fused as follows:

* Low : 0xE1
* High : 0xD5
* Extended : 0xFF