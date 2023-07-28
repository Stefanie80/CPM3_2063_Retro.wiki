### SETPART.COM

***
Menu driven tool to check and change the active partition on the SD card.   
Takes no parameters.   
It will show you the current partition table, and ask if you want to make a change.   

### COLOR.COM

***
Get/Set the current background and foreground colors for the VDP console.   
When invoked without parameters, it will print the current colors, and a short usage summary.   
To set new colors, you have to specify two new colors as single hex digits [0..F].   
Letters A..F can be upper or lower case.    
Color codes are written to the VDP without alteration, so the colors are as specified 
in Table 2-1 of the VDP programmers guide.   
These are:   
* 0 Transparent
* 1 Black
* 2 Medium Green
* 3 Light Green
* 4 Dark Blue
* 5 Light Blue
* 6 Dark Red
* 7 Cyan (Aqua Blue)
* 8 Medium Red
* 9 Light Red
* A Dark Yellow
* B Light Yellow
* C Dark Green
* D Magenta (Purple)
* E Gray
* F White

Note that "Transparent" will appear black on screen.


### XMM.RSX

***
This RSX provides access to the full 512kB RAM of the Retro! board.   
If you want to use it in your program, you should attach it to your binary using the GENCOM utility by DRI.   
The RSX creates a 2kB window area below the BDOS in common memory, and returns the base address of this window to your program.   
You can then use the read function to read any 2kB block into the window, and the write function to write back the window to a block of RAM.   
Both of these calls take a single byte as a parameter, dividing the 512kB RAM into 256x2kB blocks.   
In other words, the upper nibble of the parameter byte is used as the bank number, and the lower nibble is divided by 2 to get the offset within the selected bank.   
Please be very careful with the write function in particular. There is nothing preventing you from writing over parts of the operating system or buffers in use by CP/M. This can result in all kinds of errors, including corrupted filesystems.   

The calling convention is very similar to a normal BDOS call.   
Load the C register with 0xFF to call BDOS function 255.   
Load the B register with a 1 to initialize the window location.   
Load the B register with a 0 for read/write operations.    
For B=0, set D=0 to load a block into the window, and D=1 to write the window into a block   
For B=0, load the block number into the E register.   

Then do a "call 5" to execute the command.

The actual transfer of data is done by a single LDIR command.   

### XMMS.COM

***

This is just a little tool to test the extended memory manager RSX.   
But it is also useful for getting a quick view of what is happening outside of the normal CPU address space.   
It needs to be linked with XMM.RSX in order to work, or XMM.RSX must be loaded.   
All the program does is initialize the XMM window, read each block of memory in, and iterate over all the bytes. If a block is all zeroes, it prints a 0, else it prints a *.   
It prints one line for each 32k bank of memory.

### EXIT.COM

***

This small tool executes only 3 opcodes, DI;NOP;HALT.   
It is mostly useless on a hardware system,    
but it will cleanly exit the 2063 emulator.