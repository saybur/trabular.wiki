Here are instructions for building and deploying to an Arduino.
This requires Linux, a cable modification likely involving some soldering,
and at least a little familiarity with the command line.

First, a word of warning: you are making a hardware modification to a computer.
Use extreme caution!  Damage may result to your computer, your Arduino, yourself,
others, etc.  You and you alone are responsible.  THIS HAS NO WARRANTIES,
EXPRESS OR IMPLIED.

# Hardware

You need to connect the ADB cable to the Arduino.  This requires a bit of soldering,
or at least good wire cutting/stripping skills.  How exactly you do this is up
to you.  I personally took apart a Mini-Din 4 connector and soldered wires to the
appropriate terminals.  You need to connect:

* ADB DATA -> Arduino pin 8
* ADB GROUND -> Arduino ground

That's it.  You can also connect the ADB power line (PSW) to pin 9 if you wish, as that
may be supported in the future, but at the moment soft power is not implemented.

For a diagram of the wire, see [here](https://en.wikipedia.org/wiki/Apple_Desktop_Bus).

# Software

You should make sure you have installed, at minimum, avrdude, avr-gcc, and git.
Ubuntu users can fetch all of these by executing:

`sudo apt-get install gcc-avr avrdude git`

Navigate to a new folder somewhere and get a copy of trabular:

`git clone https://github.com/saybur/trabular.git`

You may need to edit the Makefile to get the system configured for your
Arduino.  By default (at least as of this writing) the Makefile assumes
that you are using a "standard" Arduino consisting of a ATmega328p at 16MHz
with the normal pin layout (Uno, Duemilanove, etc).

Build the software:

`make`

Ensure that the build was OK.  It should output some information about the
size consumption, which is a good indication that everything is fine.
Upload the firmware:

`make flash`

Install [trabatar](https://github.com/saybur/trabatar), which handles sending
keyboard/mouse commands to the Mac.

trabatar is in a very early stage and does not directly control the serial
port yet.  As a result, we need to setup serial to the Arduino.  You can use
any TTY software you'd like.  I personally use minicom, but the Arduino
workbench serial link works great too.  Anything that can setup /dev/ttyUSB0
(or whatever) to 38400baud, 8 bits, 1 stop bit, with no hardware handshaking
will do fine.

Once done, start the Mac, start trabatar, and enjoy using your Mac with
your current keyboard and mouse!