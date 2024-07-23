God hand has DAT files. Which each one store files inside, like a ZIP file. \n
However, God hand doesn't stablish a format for it. the DAT files may vary a lot depending on the DAT version.

# DAT Type 0
The most common type for a DAT. It is encountered on Game Model dats.
|     0x00      |
| ------------- |
|`FL` **(UInt32)**|

_Where `FL` is how much files the .DAT contains._
The adresses from all of the files in the container is gathered like this:

```
SO = 0x04
EO = (FL * 0x04) + SO
```

_Where `SO` is the Starting Offset, and `EO` is the Ending Offset._
and while iterating though the offsets, it gathers the containing file offsets using the following formula:

```
for(int i = SO; i < EO; i+=4)
    OFFSETS_ADRESSES.add(ReadUInt32(i))
```

_Where `OFFSETS_ADRESSES` is a UInt List where all the offsets are stored, and `i` is the current file offset._
`ReadUInt32` is a fictional function to return the UInt32 Value from the dat file at offset `i`.


each added uint on `OFFSETS_ADRESSES` returns is the offset where the file starts.
now, to get where the file ends, it's quite simple.

```
for(int i = 0; i < OFFSETS_ADRESSES.Count-1, i+=1)
   OFFSETS_END_ADRESSES.add(OFFSETS_ADRESSES[i+1])
OFFSETS_END_ADRESSES.add(DFL);
```

_Where `OFFSETS_END_ADRESSES` is a UInt List where all the end of the offsets are stored, and `i` is the current file offset._

The file formats are identified, but there's no names for them, because dat files it's based on indexing.
TO get the file format, you gotta iterate again.

```
for(int i = SO + (FL * 4); i < EO + (FL * 4); i+=4)
    OFFSETS_STRING.add(GetString(i,4))
```

_Where `OFFSETS_STRING` is a String List where all the file formats are stored. the file formats always store a 4 length string._

And, to save the file:

```
for(int i = 0; i < OFFSETS_ADRESSES; i+=1)
    saveFile(OFFSETS_ADRESSES[i], OFFSETS_END_ADRESSES[i], OFFSETS_STRING[i]);
```
_Where `saveFile` is a function that saves a file going from offset **A** to offset **B** of the dat file with the format name of **C**._


# DAT Type 1
The dat type 1 is just like 0, but with some changes.
|     0x00      |      0x04     |     0x08      |      0xC      |
| ------------- | ------------- | ------------- | ------------- |
|     0000      | IDV1(UInt32)  | IDV2(UInt32)  | IDV3(UInt32)  |
| SDFL(UInt32)  | Content Cell  | Content Cell  | Content Cell  |


|     0x00      |      0x04     |     0x08      |      0xC      |
| ------------- | ------------- | ------------- | ------------- |
|**FL** (UInt32)| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |