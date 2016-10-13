The Nascom 2 Card emulates a fill Nascom 2 processor card including RAM / ROM & character generator options

Configuration of the card is as follows

# Mandatory Items

| Property Name  | Value | Comment |
| -------------- | ----- |------------ |
| name | Nascom 2 | Name for use in logging and UI |
| clazz | com.codingrodent.emulator.cards.nascom2cpu.Nascom2CPUCard |Standard inbuilt class |
| order | 0 | This must always be the lowest number on any card |

# Properties

| Property Name  | Value | Mandatory ? |
| -------------- | ----- |------------ |
| VideoROM | File location of character ROM. Held as 2K .nas file | Yes |
| OperatingSystem | File location of O/S ROM. Held as 2K .nas file | Yes |
| 8KROM | File location of onboad Basic. Held as 8K .nas file| No |
| VideoRAMAddress | Location of 1K video RAM | No. Default sto 0800 |
| ScratchpadAddress | Location of 1K scratchpad RAM |No. Defaults to 0C00 |
| StartAddress | Location of execution on reset | Yes |
| BankAEnabled | Bank A memory available for use | Yes |
| BankAAddress | Location of Bank A memory devices | Default to C000 |
| BankAType | Memory type, 2708 / 2716 / 4118 / 6116  | Yes, if enabled |
| BankAFile| File location of ROM. Held as .nas file | No |
| BankBEnabled | Bank B memory available for use | Yes |
| BankBAddress | Location of Bank B memory devices | Default to D000 |
| BankBType | Memory type, 2708 / 2716 / 4118 / 6116  | Yes, if enabled |
| BankBFile| File location of ROM. Held as .nas file | No |

# Example

```
  {
    "name": "Nascom 2",
    "clazz": "com.codingrodent.emulator.cards.nascom2cpu.Nascom2CPUCard",
    "order": "0",
    "properties": {
      "VideoROM": "resources/hexdumpImages/ROM/system/CharacterGraphicsROM.nas",
      "OperatingSystem": "resources/hexdumpImages/ROM/system/NAS_SYS_3.nas",
      "8KROM": "resources/hexdumpImages/ROM/system/ROM_BASIC.nas",
      "VideoRAMAddress": "0800",
      "ScratchpadAddress": "0C00",
      "StartAddress": "0000",
      "BankAEnabled": "false",
      "BankBEnabled": "false"
    }
  }
```