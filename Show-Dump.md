Click **EDIT DUMP FILE** to open a dump (`.mfd` MWT dump, MCT or Flipper format).

![Dump window](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/dump-window.png)

Sector trailers are colored: Key A, access conditions (ACs) and Key B. The UID / manufacturer block is shown in purple. **Tag Size** is detected from the dump size: Mini (5 sectors), 1K (16), 2K (32), 4K (40 sectors: 32 of 4 blocks then 8 of 16 blocks), NTag213/215/216 (shown as numbered 4-byte pages, without keys). Select another size to display the dump with that layout. **Keys from this dump** lists the keys found in the dump.

Buttons:

- **Save Dump**: save the dump under another name.
- **Save Keys**: save the keys of this dump in a new key file.
- **Append Keys**: add the keys of this dump to an existing key file.
- **ASCII** / **Hex**: switch the data view between ASCII and hexadecimal.
- **Edit Dump**: edit the dump in the hex editor.
- **Close**
