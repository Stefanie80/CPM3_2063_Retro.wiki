The CP/M 3 BIOS jump table has a reserved slot for a system specific function.
This function encapsulates a lot of functionality for the Retro! board.

To call this function from a user program, the BDOS function 50 can be used.
Please refer to the CP/M 3 Programmers Guide for details on how to call this funtion.

Be aware that these functions are still in constant development and may change. 
Please refer to USER.Z80 before using them.

### Function Descriptions

***

	B = 0 = Memory / System / Timer
		C = 0 = Save/Load block of Memory to alternate bank
			D = R/W flag (0=read,1=write)
			E = Block number
				 Lets just expose the whole 512k RAM as 256 blocks 
				 of 2kB each to the user program through an RSX.
				 This RSX would be attached to the user program if so desired.
				 It must reserve a memory window in common memory for copying in/out blocks of memory.
				 It will flag itself for removal at init, so the next program will have the whole TPA again.
		C = 1 = Initialize RAM Management
				 This will set the base address for the memory window
				 If possible, we should at this point figure out which parts of RAM are actually available
				 Ammount of available RAM depends on the configuration of CP/M 3 during GENCPM.
		C = 2 = Set timer callbacks.
				 Both can be set at once, one in DE, one in HL.
				 To disable, set to 0. You get either 2 different callbacks at 76.25 Hz each,
				 or set DE=HL to call the same one at 152.5 Hz.
		C = 3 = Save CCP
				 Source is hardcoded bank 1, 0x100 (The TPA)
				 Destination is bank E, 0x0. Size is 0x1000 (4kB)
		C = 4 = Restore CCP
				 Source is bank E, 0x0. Size is 0x1000 (4kB)
				 Destination is bank 1, 0x100 (The TPA)
		C = 5 = Load/Save MBR
			D = R/W flag (0=read,1=write)
				Buffer adress is hardcoded to 0x8000

 	B = 1 = VDP functions
		C = 0 = Put Pixel
		C = 1 = Initialize VDP
			HL= Pointer to config bytes
				E = Options
					0 = only set mode
		C = 2 = Load font/pattern data from RAM -> VRAM
			HL= Pointer to memory buffer
				Size is hardcoded as (256*8*8)=2kB
		C = 3 = Load font/pattern data from VRAM -> RAM
			HL= Pointer to memory buffer
				Size is hardcoded as (256*8*8)=2kB
		C = 4 = Convert Font in memory
			HL= Pointer to memory buffer
				High order 128 chars will be inverted of low order chars
		C = 5 = Get/Set Colors
			D = 0=get 1=set
			E = FG:BG color code, 4 bit each
		C = 6 = Clear Screen

