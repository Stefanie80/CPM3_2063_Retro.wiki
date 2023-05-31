### Disk Structure

***

First of all, we are using a single SD card for all of our drives.
The project originally runs CP/M 2.2, and that supports a maximum drive size of 8MB.
Up to 16 of those drives can be emulated on one 128 MB partition. 
To keep my CP/M 3 implementation backwards compatible, and also allow for dual booting, i have kept that scheme in place.
But since CP/M 3 supports larger drives, I have also implemented direct access to up to 4 partitions.
Since one disk driver can only have a maximum of 16 drives, i have reduced the number of 8MB drives supported to 12.
And since all of them reside on the first partition, that partition can not be used at the same time with the 8MB drives.
