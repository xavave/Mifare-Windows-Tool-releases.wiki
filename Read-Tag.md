Place a tag on the reader and click **READ TAG**.

The **Decrypt tag** window opens. Tick the key files used to find the sector keys (`std.keys` is usually enough for a blank tag; add other key files for specific tags):

![Decrypt tag window](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/read-tag-keys.png)

The **Advanced** section (On/Off) lets you tune the hardnested attack: number of probes per sector and nonce tolerance half-range.

Click **Start decode & Read tag**. The known keys are tried first, then mfoc (nested / hardnested attack) recovers the missing ones. Progress is shown in the main window:

![Reading a tag](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/read-tag-progress.png)

When the tag is decoded, its dump is saved in the dumps folder with the UID in the file name, e.g. `Dump_9A00D612.mfd`. It can then be opened with [Edit / Analyze Dump File](Show-Dump).
