This is a generic set of registers that allows custom code running on 
the system to communicate with the attached master, and vice versa. 
Register 0 is 8 bytes long and contains data sent from the master 
to the system. Register 2 is 2 bytes long and contains data from the
system to the master.

Note again that this feature has not been tested... like, at all.
Feedback on the following scheme would be appreciated.  Also note the 
recommendations from the mothership against using ADB as a generic data 
transfer channel, and the generally slow performance of the scheme
described in this section.

### Usage

To send data to the system, issue a series of commands pushing data 
into arbitrary register 0. When all data that needs to be sent is in 
the buffer, send a special command flagging the data as ready. To check 
if the system has pulled the data, send a periodic TALK STATUS command 
and check if the data is still set (from the earlier command) or 
drained (if the system has pulled information).

The lower/upper nibble update commands operate the same way as the
keyboard commands: ensure any lower updates occur before upper updates.

Since all responses to the "talk" command require at least 2 bytes, if 
you fill register 0 with less than 2 bytes of data the ARBITRARY 
REGISTER 0 READY command will be ignored.

To get data from the system, code on the system should send an ADB 
"listen register 0" command to register 2, which sets the relevant flag 
in the TALK STATUS message. The data can be retrieved using serial 
commands to pull the data out, then cleared with the special command. 
The code on the system should be careful to check if the registers are 
empty (0x00, 0x00) prior to refilling them with new information.