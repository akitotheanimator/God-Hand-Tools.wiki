God hand has DAT files. Which each one store files inside, like a ZIP file. \n
However, God hand doesn't stablish a format for it. the DAT files may vary a lot depending on the DAT version.

# DAT Type 0
The most common type for a DAT. It is encountered on Game Model dats.
|     0x00      |
| ------------- |
|`FL` **(UInt32)**|

_Where `FL` is how much files the .DAT contains._
The adresses from all of the files in the container is gathered like this:

* `SO` = 0x04
* `EO` = (`FL` * 0x04) + `SO`

_Where `SO` is the Starting Offset, and `EO` is the Ending Offset._
and while iterating though the offsets, it gathers the containing file offsets using the following formula:

* for(`int i` = `SO`; `i` < `EO`, `i`+=4)
* `OffsetsAdresses`.add(ReadUInt32(`i`))


|     0x00      |      0x04     |     0x08      |      0xC      |
| ------------- | ------------- | ------------- | ------------- |
|**FL** (UInt32)| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |