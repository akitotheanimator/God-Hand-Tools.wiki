God hand has MD files. Which each one store informations of triangles, bones, etc. That's the file that stores models.

# *This wiki is NOT programmer friendly.*
*This wiki assumes you're a experienced programmer and that you know what you're doing.*

# Header
First of, let's start from the MD file header.

>|   0x00 (UInt32) |   0x04 (UInt16) |  0x06 (Byte)  |  0x07 (Byte)  |
>| -------------| -------------| -------------| -------------|
>|  MN(UInt32)        |   VS(UInt32) |  MC(UInt32)   |  ALI(UInt32)   |


![md1](https://github.com/user-attachments/assets/05abb6e3-33d9-427a-8670-5fc1f9d09564)


_Where:_
* **MN (Magic Number)** is the file's Magic Number (MD File identifier).
* **VS (Version)** is the number that defines the version of the current MD.
* **MC (Mesh Count)** is the number that determines how many meshes the md file contains.
* **ALI (Alignment)** aligns the file to 16 bytes.