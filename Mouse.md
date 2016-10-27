The mouse driver has a signed 16 bit accumulator for both the X and Y 
axis, which is adjusted based on the serial packets sent. Mouse buttons 
are tracked, so that a quick press/depress serial sequence is still sent 
to the attached computer.  Note that the serial interface uses a bit of
0 to indicate button up, and 1 to indicate button down (the opposite
of the ADB protocol).

Only the "classic" mouse protocol is currently supported. Bit 0 (LSB) 
of the "MOUSE, SET BUTTONS" command is the main button, bit 1 is the 
second button. As a result, only the lower nibble command is important. 
The CPI of the mouse is set in the relevant EEPROM flag.