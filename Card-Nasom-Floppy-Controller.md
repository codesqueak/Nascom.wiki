# Nascom Floppy Controller

This card is capable of controlling up to 4 dual sided drives using 77 tracks, 16 sectors, 256 bytes per sector. When using NAS-DOS, these appear as drives 0 through 7.

## Loading an Anadisk Image

Anadisk images contain track / sector / side / size data so this does not need to be specified. Four Anadisk slots are available, each representing one physical drive;

| Property Name  | Value | Comment |
| -------------- | ----- |------------ |
| ANADisk0 | Disk image location | Drive 0 to be loaded on startup |
| ANADisk1 | Disk image location | Drive 1 to be loaded on startup |
| ANADisk2 | Disk image location | Drive 2 to be loaded on startup |
| ANADisk3 | Disk image location | Drive 3 to be loaded on startup |

# Loadng a Dump Image

Dump images require all disk geomtry information to be suplied so that the image can be correctly loaded.  Four dump images are available, each representing one physical drive.

| Property Name  | Value | Comment |
| -------------- | ----- |------------ |
| Dump0 | Disk image location | Drive to be loaded on startup |
| Dump0_Tracks | Number of tracks | Usually 77 |
| Dump0_Sectors | Number of sectors | Usually 16 |
| Dump0_Sides | Number of sides | Usually 2. Can be 1 |
| Dump0_Size | Disk image location | Usually 256. Can be 128, 512 and 1024 |

This is repeated for Dump1, Dump2 and Dump3.

# Example

Anadisk and Dump loaders may be mixed.  Only drives required to be loaded need be specified.


```
  {
    "name": "Nascom Floppy Controller",
    "clazz": "com.codingrodent.emulator.cards.fdc.NascomFloppyController",
    "properties": {
      "ANADisk3": "resources/disk/anadisk/NASUTL51.DMP",
      "Dump0": "resources/disk/dump/mc-games.dsk",
      "Dump0_Tracks": "77",
      "Dump0_Sectors": "16",
      "Dump0_Sides": "2",
      "Dump0_Size": "256"
    }
  }
```






