This describes the byte-length commands that the device understands
over the SPI and UART connections.

Becuase of ADB bus timing needs, the serial data may not be checked
for up to ~100us. The hardware will buffer individual bits, but to
prevent data from being lost, it is important that the master only
fill the SPI/UART information about every 200us or so. This 
corresponds to a maximum SPI speed of about 40kHz or a serial baudrate
of 38400bps. You might be able to stretch this a little, but it is not
recommended.

### Serial Bytes to Transceiver

| Bits 7-4 | Bits 3-0 |
| -------- | -------- |
| 0000 | SPECIAL COMMANDS, SEE LOWER TABLE |
| 0001 | RESERVED |
| 0010 | ARBITRARY, PUSH REGISTER 0, LOWER NIBBLE |
| 0011 | ARBITRARY, PUSH REGISTER 0, UPPER NIBBLE |
| 0100 | KEYBOARD, PUSH KEY, LOWER NIBBLE |
| 0101 | KEYBOARD, PUSH KEY, UPPER NIBBLE |
| 0110 | MOUSE, SET BUTTONS, LOWER NIBBLE |
| 0111 | MOUSE, SET BUTTONS, UPPER NIBBLE |
| 1000 | MOUSE, ACCUMULATE X MOTION, LOWER NIBBLE, POSITIVE |
| 1001 | MOUSE, ACCUMULATE X MOTION, LOWER NIBBLE, NEGATIVE |
| 1010 | MOUSE, ACCUMULATE X MOTION, UPPER NIBBLE, POSITIVE |
| 1011 | MOUSE, ACCUMULATE X MOTION, UPPER NIBBLE, NEGATIVE |
| 1100 | MOUSE, ACCUMULATE Y MOTION, LOWER NIBBLE, POSITIVE |
| 1101 | MOUSE, ACCUMULATE Y MOTION, LOWER NIBBLE, NEGATIVE |
| 1110 | MOUSE, ACCUMULATE Y MOTION, UPPER NIBBLE, POSITIVE |
| 1111 | MOUSE, ACCUMULATE Y MOTION, UPPER NIBBLE, NEGATIVE |

The keyboard and arbitrary register PUSH commands must occur in lower,
then upper order. See the later sections for details.

### Special Commands

| SPI Data | Action | Notes |
| -------- | ------ | ----- |
| 0x00 | NO ACTION | | 
| 0x01 | TALK STATUS | 1 |
| 0x02 | ARBITRARY REGISTER 0 READY | 2 |
| 0x03 | ARBITRARY CLEAR REGISTER 0 | 3 |
| 0x04 | ARBITRARY CLEAR REGISTER 2 | |
| 0x05 | KEYBOARD CLEAR REGISTER 0 | |
| 0x06 | MOUSE CLEAR BUTTONS | |
| 0x07 | MOUSE CLEAR ACCUMULATED X MOTION | |
| 0x08 | MOUSE CLEAR ACCUMULATED Y MOTION | |
| 0x09 | RESERVED | |
| 0x0A | RESERVED | |
| 0x0B | RESERVED | |
| 0x0C | TALK ARBITRARY REGISTER 2 BYTE 0 LOWER NIBBLE | |
| 0x0D | TALK ARBITRARY REGISTER 2 BYTE 0 UPPER NIBBLE | |
| 0x0E | TALK ARBITRARY REGISTER 2 BYTE 1 LOWER NIBBLE | |
| 0x0F | TALK ARBITRARY REGISTER 2 BYTE 1 UPPER NIBBLE | |

1. See the next section for details about what is returned.
2. This flags arbitrary register 0 for a service request (if needed) 
and allows the data to be sent: without sending this command the 
contents of register 0 are not reported to the computer. This command
is ignored if there are less than 2 bytes in register 0.
3. This automatically clears the above flag as well.

### Talk Packet Format

These are the packets sent from the transceiver back to the master 
in response to the various TALK commands:

| Bits 7-4 | Bits 3-0 |
| -------- | -------- |
| 0000 | NO INFORMATION |
| 0001 | RESERVED |
| 0010 | RESERVED |
| 0011 | RESERVED |
| 0100 | ARBITRARY REGISTER 2 BYTE 0 LOWER NIBBLE |
| 0101 | ARBITRARY REGISTER 2 BYTE 0 UPPER NIBBLE |
| 0110 | ARBITRARY REGISTER 2 BYTE 1 LOWER NIBBLE |
| 0111 | ARBITRARY REGISTER 2 BYTE 1 UPPER NIBBLE |
| 1000 | TALK STATUS DATA |
| 1001 | RESERVED |
| 1010 | RESERVED |
| 1011 | RESERVED |
| 1100 | RESERVED |
| 1101 | RESERVED |
| 1110 | RESERVED |
| 1111 | NO INFORMATION |

The status data is organized as follows:

| Bit | Information |
| --- | ----------- |
| 3 | Arbitrary register 2 filled (1) since last clear |
| 2 | Arbitrary register 0 is set (1) or drained (0) |
| 1 | Reserved |
| 0 | Keyboard buffer less than (0) or more than (1) half full |