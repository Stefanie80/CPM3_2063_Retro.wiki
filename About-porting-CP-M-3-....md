While working on this port of CP/M 3, i have made many discoveries that took much too long to figure out.  
When reading the System Guide, one gets the impression that all the interfaces are clearly defined.  
You might even fall for the illusion that you know what you have to do.  
After all, you need to implement a BIOS, right?  
And all the BIOS calls are documented in the System Guide, right?

Kinda. Those calls are there. They take place.  
But they do not call "your" code.  
They take place in between the BDOS binary parts and the code in BIOSKRNL.ASM, which is supplied by Digital Research.  
So you don't actually implement all the functions to store the sector, track and dma values for disk access, for example.  
What you do instead, you declare the buffer values for those values as "extrn" in a source file that uses them.

Now you might feel compelled to exclaim: "I don't need that file at all, I can do that myself!"  
But there is so much more to consider.  

If you read / hear about the advantages of CP/M 3, two of the major improvements are allowing multiple types of disk drives with separate controllers, and the very flexible I/O redirection. A lot of that logic is implemented in BIOSKRNL.ASM, but not really documented anywhere. Neither is it really well documented how BIOSKRNL.ASM actually calls your hardware dependent code.

Documenting the whole interface would require more time than I can spare right now, but I'll surely elaborate further on this topic in the future. In the meantime, you have been made aware of the impending confusion. I highly reccoment studying BIOSKRNL.ASM in conjunction with the System Guide. And then look at BIOS3.ASM and SDD.ASM for examples of how your code will be called, where the parameters will be etc.

Notes here will be structured according to the sections in the CP/M 3 System Guide.


### Notes on Section 2.5 Disk I/O

***

This is one of the worst parts of the whole documentation.   
Almost the whole section is useless, and none of the important stuff is explained.   
First, forget about the SETTRK, SETSEC and SETDMA routines.    
Then forget about the READ and WRITE functions as well.   
You don't need any of that. All of that is already implemented in BIOSKRNL.ASM.   
Also, don't fall for the idea you were done with a DPH as described in section 3.3   

Instead, refer to Section 4.7   
It describes the XDPH, and that is what you actually need.   
Basically it is a DPH with some additional fields _before_ the label.   
Your READ and WRITE routines now have to import some global variables.   
The crucial variables are:   
**@ADRV**: The absolute drive number. This is the position of the drive in the drive table.     
**@RDRV**: Relative drive number. This number is taken from the XDPH. CP/M 3 supports multiple disk controllers with multiple drives each.     
       For each controller, you should write a separate driver. And if your driver supports multiple drives, the @RDRV number is what          
       distinguishes them.    
**@TRK,@SECT**: The track and sector of the block of data to be read or written     
**@DMA**: The buffer address where the data should be read to, or written from     
**@DBNK**: The bank number where the data buffer actually is. You have to switch to this bank right before the READ/WRITE operation.     
**@CBNK**: The bank number that you should set after the READ/WRITE operation.     

Then there are some less crucial ones, that you should know about:     
**@ERMDE**: This is the current Error Mode of the system.      
Depending on this value, you should either print error messages to the console, or just quietly return them to BDOS.     
**@CNT**: The multisector count. If BDOS wants to read or write multiple sectors, it will set this field. You can safely ignore it, because BDOS will still call the READ/WRITE routines for each single sector. But you can use this value to optimize your routine.     
     



### Notes on Section 3.4.2 Character I/O Functions

***

This section is especially misleading.     
Every single function in this section is already implemented in BIOSKRNL.ASM.     
For character output, you really have to implement a single function called "?co" and declare it public in your BIOS.     
This function will get called with the device number in the B register.      
Devices are numbered by the order they appear in the device table @DEVTBL.      
Your ?co function must then evaluate the value in B and jump to the appropriate hardware output routine.

Input is much the same.     
You have to provide a public function called "?ci".    
It will be called with a device number in the B register.    
You have to evaluate the B register and call the input routine of the specified device.     
Those routines must follow the conventions in Section 3.4.2 when it comes to the return values.    

The routines in BIOSKRNL.ASM will look at the I/O vector words (@COVEC, @CIVEC ...) and     
call your functions for the devices that are specified by those vectors.     
If you want to change the default assignments, you have to modify the values in the "?init"     
function at the beginning of the BOOT.ASM file.     
The MSB of each vector corresponds to the first device in @DEVTBL,     
the LSB corresponds to the last device in @DEVTBL.     
You can set multiple bits in each vector to activate multiple devices.     
For example, my BOOT.ASM sets @COVEC to 0x9000, thus setting bits 15 and 12.     
This activates device 0, the A channel of the SIO, and device 3, the VDP console, for output.    

Once this is properly implemented, the user can change the assignments     
at runtime using the DEVICE command. This allows for very flexible configuration.    
For example if you don't use the VDP, you can turn it off to save a call for each    
character written to the console. One could also disable the SIO output if they use the VDP console exclusively.     
Or one could enable output to the printer simultaneously, to get a hardcopy of a programs output.    


### Notes on Section 5.2 CPMLDR & LDRBIOS

***

Now that i finished rewriting my LDRBIOS, there are some findings I want to share with the world.    
First, you do not need a full XDPH for the loader.     
The pointers to the read/write/login routines are not needed.    
That is a minor thing, they don't hurt if they are there.    
The most important finding is about sector sizes.    
Before CP/M 3, CP/M only supported drives with 128 byte sectors.     
If you wanted to use a different drive, you had to do deblocking in the BIOS       
and hand 128 byte pieces to BDOS, basically emulating the sector size.    
This is not a requirement for CP/M 3.     
It can support drives with sector sizes of 128, 256, 512, 1024, 2048 or even 4096 byte sectors.    
But in order for the built-in deblocking function to work,     
you have to implement the MOVE function in your LDRBIOS.     
This function is not required otherwise, CPMLDR uses it exclusively for deblocking.    
The really frustrating part is, there actually IS a working function called "move:" in the CPMLDR.    
That does almost the same thing as the BIOS function. But CPMLDR doesn't use it for deblocking.     
In theory, this "move:" function could be replaced by a jump to the BIOS MOVE function,     
so it could benefit from the faster moving with LDIR as opposed to the byte-by-byte moving the CPMLDR does in 8080 assembly.    
