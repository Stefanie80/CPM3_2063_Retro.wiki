### Booting

***

The boot process on the Retro works a little bit differently than on a classic 8-bit system.
In the original CP/M 2.2 implementation, the whole OS resides in the reserved boot tracks of the first 8MB drive.
The ROM code loads the 16kB from those tracks into RAM at 0xC000 and then jumps to this address.

This presented a challange for implementing CP/M 3, because it has to be loaded into RAM from the top down.
For that reason, the boot loader has to copy itself to lower RAM before loading CPM3.SYS from disk. 
The boot loader then loads the resident part of the BDOS and the BIOS to the top of RAM, and the banked parts to RAM bank 0 from address 0x8000 downwards.
But since the bootloader resides in that bank 0, that puts a hard limit on the size of the banked portion of CP/M 3. Were it to grow too large, it would overwrite the bootloader while loading the OS, resulting in a system crash.

The current version of the bootloader is ~7500 Bytes, including 2048 Bytes for a bitmap font for the VDP.
The banked portion of CP/M 3 starts at address 0x1E00, or 7680 bytes. So there is not much room left. The font data can probably be overwritten safely, but that same area is also used for directory buffers after booting. All of this is to be considered when expanding the system or relocating functions.

Once the bootloader has moved itself down to lower RAM, it initializes the VDP to text mode and loads the basic font.
Right now, the bootloader is configured to load CPM3.SYS from the first 8MB drive on the first partition. 
Once the OS is loaded and initialized, all configured drives are available and CCP.COM is then loaded from drive A:, which is configured to the second partition of the SD card. 
The boot code loads the CCP to address 0x100, and immediately copies it into bank E for later.
Once the CCP is saved, it loads the font data from VRAM to RAM, and saves it into bank E, too.
Then, the upper half of the font (chars 128-255) are overwritten with inverted versions of the lower half chars. This modified font is then also saved to bank E. The modified font is currently used as default. This means the MSB of the character acts as a flag to print inverse text.

At this time, i have created a separate ROM loader for this project. 

It is a complete rewrite with little left of the original.  
It reads the MBR, examines the partition table, and boots the first partition marked as active/bootable.
It still initializes the VDP early on with a nice logo, and both the bootloader and CP/M3 tie in nicely with that, to form a clean startup process. Yet it still is backwards compatible and should boot a card with John's implementation of CP/M 2.2 on it.   
The new Setup menu offers 4 configuration blocks, each of which is tied to one of the 4 possible MBR partitions by default. 
These configuration blocks hold 16 bytes each, and are loaded into the CPU registers when the ROM hands over control to the OS or Loader. 
Some of them have already been assigned a function, and all of it can be configured from the menu.
In Override Mode, the partition table is ignored and all values are taken from the configuration blocks.
That allows loading an OS from any LBA block regardless of partition boundaries. Use with Caution.

Plans for the future include:
Baudrate setting for the ROM itself
Automatically enable VDP in COVEC if detected
Maybe expand config area for up to 16 configurations
Include 2nd (6x8) VDP bitmap font for Text Mode

I have also written a tool called SETPART that allows the user to change the active partition flag. This tool will only work on this specific port of CP/M 3. Since the OS only sees the individual drives/partitions on the SD card, there is no native way to access the MBR, which is outside any partition. There are basically two ways around that. 

One way would be to include the SPI/SD card code in the tool. This would allow the same tool to work on CP/M 2.2, but it would be prone to crashing. Because of the shared I/O port for SPI/RAM banking, there needs to be a buffer for the bit values of that IO port. But that buffer byte is not accessible from userspace. Therefore, there is no way of making sure those bits don't get corrupted. Since we can't read the initial value, we have no way to safely restore it afterwards.

The other way, the one I have chosen, is to add a little extra code to the BIOS. Specifically, I added a sub call to the USER function. Calling the USER function with B=0,C=5,D=R/W will either read or write the MBR to/from the card. The buffer for this is hardcoded to 0x8000. This has been done because it needs to be in common memory. The D register acts as a R/W flag. D=0 will read the MBR to 0x8000. The tool then parses and optionally modifies the partition table in RAM. When done, it calls the same function with D=1, causing the buffer beeing written back to the MBR.

The scope of the tool is therefore limited. But it could help with dual/multi booting in some scenarios. 