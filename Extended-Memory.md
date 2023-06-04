### Memory Management

***

The 2063 Retro! has a total of 512kB of RAM. And while CP/M 3 makes some use of those extra RAM banks, that wasn't really satisfying to me. First of all, I had no way to check how much of that RAM is actually used. And more than that, there is no mechanism for a normal program to use that extra memory. 

But any access to this RAM must always be done from common memory, and needs a buffer there. I didn't want to sacrifice a part of RAM for a buffer and probably code that few programs would even use. Instead, I just implemented some simple functions in the BIOS, but the buffer and most of the code will reside in an RSX module.

This module will get loaded with the program that uses it, therefore not wasting any memory otherwise.
It creates the buffer window and tells the BIOS its address. It intercepts calls to BDOS function 255, which the user program can then use to read/write blocks of memory into/out of the window buffer.

