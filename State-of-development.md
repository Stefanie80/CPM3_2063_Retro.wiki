### Fully working:

***

* Serial I/O on both SIO channels
* Read/Write access to up to 12 simulated 8MB disk drives on the first partition on the SD card.
* Read/Write access to up to 3 partitions on the SD card, up to 256MB (-1 Byte) per partition.
* Real time clock, using CTC channel 3 in interrupt mode 2.
* RAM bank switching.


### Partially working:

***


VDP console:

Simple text output is working, but no control functions are implemented yet.

RAM access:

It is now possible to copy any 2k part of the extended 512kB RAM into a designated window.
Writing and management functions yet to come.

### Untested:

***


Printer port.
Joystick inputs

### Not implemented yet:

***


Terminal control functions

IRQ driven serial ports

