# Supported Disk Image Formats

The emulator supports disk images in two format, Anadisk and Dump. These are detailed below.

## Anadisk Dump Format

The emulator is capable of reading disk images produced using the [Anadisk](http://www.8bit-micro.com/anadisk-man.htm) program.  These files have the following format.  

* ACYL  Actual cylinder, 1 byte
* ASID  Actual side, 1 byte
* LCYL  Logical cylinder; cylinder as read, 1 byte
* LSID  Logical side; or side as read, 1 byte
* LSEC  Sector number as read, 1 byte
* LLEN  Length code as read, 1 byte
* COUNT Byte count of data to follow,  2 bytes.If zero,  no data is contained in this sector.

The logical cyclinder and side values are ignored by the loader

## Dump

This is just a binary dump of the data on the disk.  To decode you will need to know the layour of the disk.  For most most .dmp files, this is 77 tracks, 16 sectors, 2 sides, 256 byte sper sector.

The basic layout is:

    disk
       track
          Side 0 sectors
          Side 1 sectors if used


 


