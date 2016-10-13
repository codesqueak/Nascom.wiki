The RAM 'A Card emulates first generation Nascom RAM card.  This is capable of supporting up to 32K RAM with 4K EPROM

Configuration of the card is as follows

# Mandatory Items

| Property Name  | Value | Comment |
| -------------- | ----- |------------ |
| name | Nascom RAM 'A' | Name for use in logging and UI |
| clazz | com.codingrodent.emulator.cards.nascommemory.Nascom32KRAMA |Standard inbuilt class |
| order | 1 | Any card slot above the CPU |

# Properties

| Property Name  | Value | Mandatory ? |
| -------------- | ----- |------------ |
| StartAddress | Location of memory | Defaults to 1000 |
| Size | Memory size | 16K or 32K/ Defaults to 32K  |
| ROMEnabled | Allow EPROMS | Yes |
| ROMAddress | Location of memory devices | Default to D000 |
| ROM | File location of ROM. Held as .nas file | Yes |



# Example

```
 {
    "name": "Nascom RAM 'A'",
    "clazz": "com.codingrodent.emulator.cards.nascommemory.Nascom32KRAMA",
    "order": "1",
    "properties": {
      "StartAddress": "1000",
      "Size": "32K",
      "ROMEnabled": "true",
      "ROM": "resources/hexdumpImages/ROM/system/NAS_DOS_14.nas",
      "ROMAddress": "D000"
    }
  }
```