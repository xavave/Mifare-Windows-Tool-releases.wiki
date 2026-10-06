![MWT](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/mwt-logo.png)

**Mifare Windows Tool (MWT)** reads, decodes, clones and edits MIFARE Classic tags on Windows with a PC/SC NFC reader (tested with ACS ACR122U).

**Download:** [latest release](https://github.com/xavave/Mifare-Windows-Tool-releases/releases/latest)

## Main window

![Main window](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/main-window.png)

- The right panel shows the output of the NFC tools (reader detected, tag UID, ATQA / SAK, decoding progress). The title bar shows the UID of the last tag detected.
- **Enable Periodic Tag AutoScan**: checks every 3 seconds if a new tag is on the reader.
- **Easy mode**: reuses the existing dump of a tag when one is found instead of decoding it again.
- The yellow button under the log pauses / resumes its refresh. **Abort** stops the running task.

## Features

- [Read Tag](Read-Tag)
- [Write Tag](Write-Tag)
  - [Factory Format](Write-Tag#factory-format)
  - [Clone Tag](Write-Tag#clone-tag)
- [Edit Key Files](Edit-Key-Files)
- [Edit / Analyze Dump File](Show-Dump)
- [Tools / Options](Tools-Options): language, compare dumps, dump conversion, change UID
- [LibUsbK driver (upgrading from MWT 1.x)](LibUsbK-Driver)

## Help / Info

![Info](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/info.png)

MWT is free. If it is useful to you, you can support it with the **Donate** button (PayPal).

## Credits

MWT uses the following tools, built for Windows (PC/SC):

- [libnfc](https://github.com/nfc-tools/libnfc) (nfc-list, nfc-mfclassic), [fork with extra tools](https://github.com/xavave/libnfc_with_extra_tools)
- [mfoc hardnested](https://github.com/vk496/mfoc/tree/hardnested)
- [libfreefare](https://github.com/nfc-tools/libfreefare) (mifare-classic-format)
