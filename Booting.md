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

Right now, the bootloader is configured to load CP/M3.SYS from the first 8MB drive on the first partition. Once the OS is loaded and initialized, all configured drives are available and CCP.COM is then loaded from drive A:, which is configured to the second partition of the SD card.