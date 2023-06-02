### Disk Structure

***

First of all, we are using a single SD card for all of our drives.
The project originally runs CP/M 2.2, and that supports a maximum drive size of 8MB.
Up to 16 of those drives can be emulated on one 128 MB partition. 
To keep my CP/M 3 implementation backwards compatible, and also allow for dual booting, i have kept that scheme in place.
But since CP/M 3 supports larger drives, I have also implemented direct access to up to 4 partitions.
Since one disk driver can only have a maximum of 16 drives, i have reduced the number of 8MB drives supported to 12.
And since all of them reside on the first partition, that partition can not be used at the same time with the 8MB drives.

The filesystem on the 8MB drives can have up to 511 files each. 8MB / 512 equals 16kB per file. For a CP/M system, that is a reasonable average. On the larger partitions, I have configured the filesystem to hold up to 1023 files. On a 256 MB partition, that would equal an average filesize of 256kB, which is very unlikely to ever happen. But increasing the number of possible files increases the size of the allocation vectors in RAM. The current configuration is a compromise that is rather inefficient for a 256 MB partition, but it works. A partition size of 32-128 MB would be more reasonable.

The 4 primary partitions on the SD card are located using the partition table. The size is then set accordingly during cold boot.

The 8MB emulated drives all reside on the first partition, and their offsets from the start are hardcoded in the driver. During cold boot, the starting block of the first partition is added to these offsets. Therefore, the first partition can start at an arbitrary position, but the locations within that partition are fixed.


### Possibilities

***
If the support for 8MB drives is not desired, quite a bit of common memory can be saved. To do so, only the XDPH's for those drives need to be commented out. At some point, this may be a flag with IF / ENDIF blocks.
Each XDPH is 36 Bytes, not including allocation vectors. So disabling those drives would save at least 432 Bytes.