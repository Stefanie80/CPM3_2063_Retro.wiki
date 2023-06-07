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

The VDP console now handles the most common control codes, as well as some functions of the ADM3 terminal command set.

The single-byte commands are Space/Backspace, Linefeed/Upline, Carriage return and Clear Screen.

Multi-Byte commands implemented are cursor positioning (ESC=XY), 

set reverse text (ESC G 4/T) and normal text (ESC G 0/P).


RAM access:

It is now possible to copy any 2k part of the extended 512kB RAM into a designated window.

The contents of said window can be written back to any 2kB block of RAM.

### Untested:

***


Printer port.
Joystick inputs

### Not implemented yet:

***


IRQ driven serial ports

