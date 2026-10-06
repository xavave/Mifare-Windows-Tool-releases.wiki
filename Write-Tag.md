Put a tag on the reader and click **WRITE TAG**.

If MWT does not know the tag yet, it first asks you to read and decode it (see [Read Tag](Read-Tag)): its keys are needed to write on it, even for a blank tag. The **Write Tag** window then opens. Choose **Factory Format** or **Write Dump (Clone)**.

## Factory Format

Resets every sector to the factory state (blank data, default keys `FFFFFFFFFFFF`, default access conditions).

![Factory format](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/write-tag-format.png)

## Clone Tag

![Write dump (clone)](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/write-tag-clone.png)

1. **Source dump**: the dump to write on the tag.
2. **Target tag dump file**: the dump of the target tag (filled in automatically after reading it), used to know its keys.
3. Choose the options, then click **Start cloning**.

Options:

- **Use the following Access Conditions for all sectors**: `FF078069` is the default value. The button next to it opens a MIFARE Classic access bits calculator.
- **Advanced: Enable writing to manufacturer block**: writes block 0 (UID). Only on "magic" tags.
- **Write on specific blocks only**: first and last block to write.
- **Keys**: write using Key A or Key B.
- **Error Handling**: tolerate errors or halt on errors.
- **Tag Type**: *Not 0 writable (w)*, *chinese magic unlocked / gen1 (W)* or *chinese magic direct / CUID / gen2 (C)*.
