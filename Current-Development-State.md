Support for keyboards and mice is beta-level: they work fine on my 
system, but I'm sure there are plenty of bugs still lurking in the code.  
The arbitrary device is untested.  I'm releasing this as-is to help get
additional eyes on the code, and to gauge the level of interest in
the project.

The only hardware tested so far is an Arduino on a 
[IIsi](https://en.wikipedia.org/wiki/Macintosh_IIsi), but the firmware 
should work across a range of AVR devices using several different clock 
sources.

Some plans for the immediate future:

* Finishing testing on different AVR hardware.
* Ensuring that the arbitrary device works.

Longer term features may include:

* Improving performance to allow 8MHz parts to work.
* Adding support for the extended mouse protocol.