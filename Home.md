![MWT](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/mwt-logo.png)

**Mifare Windows Tool (MWT)** reads, decodes, clones and edits MIFARE Classic tags on Windows with a PC/SC NFC reader (tested with ACS ACR122U) or PN532 UART reader

**Download:** [latest release](https://github.com/xavave/Mifare-Windows-Tool-releases/releases/latest)

## Main window

![Main window](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/main-window.png)

- The right panel shows the log: tag detection, output of the NFC tools (decoding, writing...). The title bar shows the UID of the tag on the reader, "No tag" or "No reader".
- **Automatic tag detection** (on by default): MWT listens to the reader events (Windows PC/SC, no polling). When a tag is placed, its UID is read at once and its type (MIFARE Classic 1K / 4K, Ultralight / NTAG...) is shown in the log; removing the tag and unplugging / plugging the reader are detected too. Detection is paused while a tag is being read or written.
- **Easy mode**: reuses the existing dump of a tag when one is found instead of decoding it again.
- The yellow button under the log pauses / resumes its refresh. **Abort** stops the running task.

## Features

- [Read Tag](Read-Tag)
- [Write Tag](Write-Tag)
  - [Factory Format](Write-Tag#factory-format)
  - [Clone Tag](Write-Tag#clone-tag)
- [Edit Key Files](Edit-Key-Files)
- [Edit Dump File](Show-Dump)
- [Tools / Options](Tools-Options): language, compare dumps, dump conversion, change UID
- [LibUsbK driver (upgrading from MWT 1.x)](LibUsbK-Driver)

## Help / Info

![Info](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/info.png)

MWT is free. If it is useful to you, you can support it! 
 [![Donate](https://img.shields.io/badge/Donate-PayPal-blue.svg?logo=paypal)](https://www.paypal.com/donate/?hosted_button_id=V5ZP47AVFHRVY)

## Credits

MWT uses the following tools, built for Windows (PC/SC):

- [libnfc](https://github.com/nfc-tools/libnfc) (nfc-list, nfc-mfclassic), [fork with extra tools](https://github.com/xavave/libnfc_with_extra_tools)
- [mfoc hardnested](https://github.com/vk496/mfoc/tree/hardnested)
- [libfreefare](https://github.com/nfc-tools/libfreefare) (mifare-classic-format)
