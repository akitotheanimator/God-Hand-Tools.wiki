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

|     0x00      |      0x04     |     0x08      |      0xC      |
| ------------- | ------------- | ------------- | ------------- |
|**FL** (UInt32)| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |