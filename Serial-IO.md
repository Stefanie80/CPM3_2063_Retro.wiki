# General Notes

The Z80 CTC in combination with the Z80 SIO allow for a wide range of possible baudrates.  
It is indeed possible to implement almost all the baudrates listed in the CP/M 3 manuals on the Z80 Retro!.  
But at the time of release of CP/M 3, 19200 bps was the highest supported baudrate.  
The Z80 SIO can drive much higher speeds of course. 

But to allow the user to select these higher baudrates with the DEVICE.COM tool, they have to be mapped to other baudrates known to said tool.  
Keep in mind, the BIOS internally does not deal with baudrate values at all. It only has a single 4 bit variable to distinguish 16 possible baudrates, one of which is reserved for devices without boudrate like centronics printers. If we wanted to implement an option to set "[115k]" directly, we would have to re-write the DEVICE tool. And of course any original software would still show and use a different value.  

All 9 baudrates above 600 supported by DEVICE.COM can be implemented by simply setting a different time constant when initializing the CTC for that channel. That should cover the vast majority of actual serial terminals, printers, modems, and serial ports on computers. 
The baudrates above 19200 have been mapped to baudrates below [600].  
Specifically, 38400 baud is mapped to [300], 57600 baud is mapped to [150] and 115200 baud is mapped to [134].  

The lowest three baudrates, 50, 75 and 110, are not implemented at this point.  
They are on the roadmap however. Since teletypes were a common thing in the days of CP/M, and the creator of the Z80 Retro! board owns an original working one, I want to make sure to add those lower baudrates as well. But this will require deeper changes to the initialization code, as they do not only require a different time constant, but also a different clock divisor. And there are only 3 possible values left. To support the widest range of devices possible, I wouldn't want to simply stick to the defaults here.  
Instead, additional research is needed in order to make a wise descision.

# On the DEVICE.COM tool

Don't be fooled by the documentation.

Wherever you look, the DEVICE command is depicted with a syntax like: "DEVICE device [XON | NOXON | baudrate]"

Not only does it not mention the fact that you can just omit the protocol part, anywhere.  
It also always depicts a space in between the device name, and the opening '['.  
But that is explicitly not allowed. DEVICE will complain about an illegal delimiter.  
But it doesn't tell you that the only legal delimiter is no delimiter at all.  
That of course makes the syntax easier and shorter, which is a good thing.  
But the documentation doesn't reflect it, which is a bad thing.  

So the real syntax is:  
`DEVICE sio-a[9600]`  
to set 9600 bps, for example.

Just running DEVICE without parameter will list the devices and current settings, and then prompt you for a new assignment.  
There, you can just enter   
`sio-a[134]`   
to set 115200 baud, for another example.

The third way to set the baudrate is as part of an IO redirection. If you wanted to direct the console to both serial ports A and B, and set port A to 9600 baud, and port B to 600 baud, you would use the following command:   
`device con:=sio-a[9600], sio-b[600]`   

Keep in mind that no matter which way the change is made, CP/M will use the new baudrate from the very next character. You have to change the settings of your terminal and serial port on the other end manually. Unless and until then, you will see only garbage coming from the Retro!, if anything. Once the new baudrate has been set correctly on the terminal side, pressing RETURN should show the prompt again.

It is important to note here that the firmware and bootloader are configured to use SIO port A at 9600 bps. This is the widest accepted default.  
If you want to **always** use a different speed, you can set that speed with a DEVICE line in your PROFILE.SUB file.