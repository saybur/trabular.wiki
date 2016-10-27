The device accepts serial packets that encode the normal keycodes for 
the Extended Keyboard II.  Tables for the keycodes are widely available 
online. Translation between whatever you are using for your keyboard 
source and the ADB keycodes is left as an exercise to the implementor.

The lower nibble command will update a temporary variable. The upper 
nibble command will be added to the temporary lower nibble data and 
will be pushed into a ring buffer. Ensure that commands go in 
lower->upper order or you may get corrupted keyboard data.

As part of the keyboard push commands, register 2 will automatically be 
updated with the correct meta-key data.  The keyboard code will also 
automatically handle doubling-up the 0x7F and 0xFF reset key press, per 
technical note HW01. The internal buffer for the keyboard allows up to 
16 presses to be accumulated before overflow occurs, which will cause 
keycodes to be dropped.

Since most implementors will likely be powering the IC from the ADB 
power source, the power switch (reset) button keycode is reported on
the *data line* only. External hardware is needed for dropping
the PSW line to start soft-power systems (if the system supports it).