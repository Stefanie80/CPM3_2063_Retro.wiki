While working on this port of CP/M 3, i have made many discoveries that took much too long to figure out.
When reading the System Guide, one gets the impression that all the interfaces are clearly defined. You might even fall for the illusion that you know what you have to do. After all, you need to implement a BIOS, right? And all the BIOS calls are documented in the System Guide, right?

Kinda. Those calls are there. They take place. But they do not call "your" code. They take place in between the BDOS binary parts and the code in BIOSKRNL.ASM, which is supplied by Digital Research. So you don't actually implement all the functions to store the sector, track and dma values for disk access, for example. What you do instead, you declare the buffer values for those values as "extrn" in a source file that uses them.

Now you might feel compelled to exclaim: "I don't need that file at all, i can do that myself!"
But there is so much more to consider. 

If you read / hear about the advantages of CP/M 3, two of the major improvements are allowing multiple types of disk drives with separate controllers, and the very flexible I/O redirection. A lot of that logic is implemented in BIOSKRNL.ASM, but not really documented anywhere. Neither is it really well documented how BIOSKRNL.ASM actually calls your hardware dependent code.

Documenting the whole interface would require more time than I can spare right now, but I'll surely elaborate further on this topic in the future. In the meantime, you have been made aware of the impending confusion. I highly reccoment studying BIOSKRNL.ASM in conjunction with the System Guide. And then look at BIOS3.ASM and SDD.ASM for examples of how your code will be called, where the parameters will be etc.